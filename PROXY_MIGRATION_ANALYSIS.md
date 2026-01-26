# DUI2 Proxy/Multi-User Web Server Migration Analysis

## Summary

This document analyzes the complexity of moving the DUI2 backend behind a multi-user web server or reverse proxy (e.g., nginx, Gunicorn/uWSGI).

**Overall Assessment:** Moderately complex due to architectural barriers in the current implementation.

---

## Current Architecture

```
                    ┌─────────────────────────────────┐
                    │   Multi-User Auth Server        │
                    │   (port 34567)                  │
                    └──────────────┬──────────────────┘
                                   │ login → spawn new process
           ┌───────────────────────┼───────────────────────┐
           ▼                       ▼                       ▼
    ┌─────────────┐         ┌─────────────┐         ┌─────────────┐
    │ User A      │         │ User B      │         │ User C      │
    │ DUI2 Server │         │ DUI2 Server │         │ DUI2 Server │
    │ port 45679  │         │ port 45680  │         │ port 45681  │
    │ + own dir   │         │ + own dir   │         │ + own dir   │
    └─────────────┘         └─────────────┘         └─────────────┘
```

**Key characteristics:**
- Uses Python's built-in `http.server.BaseHTTPRequestHandler` and `socketserver.ThreadingTCPServer`
- Each user gets a dedicated server process with its own working directory
- Custom `ReqHandler` class handles GET/POST requests
- Authentication via simple in-memory token storage
- Streaming responses use custom `/*EOF*/` delimiter instead of standard HTTP

---

## Critical Barriers (High Complexity)

### 1. `os.chdir()` in Request Handling

**Location:** `src/dui2/server/run_server.py:313`

```python
nodes_dir = "run_dui2_token_" + token_from_cli
os.mkdir(nodes_dir)
os.chdir(nodes_dir)  # CRITICAL: Changes process-wide state
```

**Problem:** Changes the working directory for the entire process. In a multi-threaded or WSGI environment, concurrent requests would interfere with each other.

**Fix Required:** Use absolute paths throughout instead of relying on working directory.

---

### 2. Global Module State

**Location:** `src/dui2/server/init_first.py:6-46`

```python
class ini_data(object):
    def set_data(self, par_def = None):
        global win_exe
        global lim_pth
        global token
        # ... more globals
```

**Problem:** Server initialization sets module-level globals that persist across requests. Multiple requests in the same process would overwrite each other's state.

**Fix Required:** Refactor to request-scoped context or thread-local storage.

---

### 3. Custom EOF Streaming Protocol

**Location:** `src/dui2/client/exec_utils.py:108-120`

```python
for count_times in range(times_loop):
    tmp_dat = req_get.raw.readline()
    line_str = str(tmp_dat.decode('utf-8'))
    if '/*EOF*/' in line_str:
        logging.info('/*EOF*/ received')
        break
```

**Problem:** Uses a custom `/*EOF*/` sentinel instead of standard HTTP Content-Length or chunked transfer encoding. Relies on raw socket reading which proxies may buffer, chunk, or fail on.

**Fix Required:** Implement proper HTTP chunked transfer encoding or Content-Length headers.

---

### 4. Per-User Subprocess Spawning

**Location:** `src/dui2/multi_user/http_multi_user_system.py:78-86`

```python
new_dui2_server = subprocess.Popen(
    args = cmd_lst, shell = False
)
self.lst_dui2_servers.append(new_dui2_server)
msg_dict = {
    "token": token_or_message,
    "port": new_port
}
new_port += 1  # Naive port allocation
```

**Problem:** Each login spawns a new server process on an incrementing port with no collision detection or pooling.

**Fix Required:** Implement proper port allocation service or reverse proxy mapping.

---

## Migration Options

### Option 1: nginx Reverse Proxy (Minimal Changes)

**Feasibility:** 2/10 - Not Recommended

**Challenges:**
- The `/*EOF*/` streaming pattern breaks through proxy buffering
- Per-user server spawning requires complex routing
- Working directory changes would require process per server instance

**Effort:** 40-50 hours for modest gains

---

### Option 2: WSGI Migration (Flask/FastAPI)

**Feasibility:** 5/10 - Moderate Effort

**Changes Required:**
1. Refactor request handler classes to Flask/FastAPI routes
2. Implement request-scoped context instead of globals
3. Replace streaming EOF protocol with proper HTTP chunked encoding
4. Move per-request state from globals to request context
5. Implement proper session handling

**Effort:** 60-80 hours

**Pros:**
- Standard WSGI deployment (nginx + Gunicorn)
- Horizontal scaling with load balancing
- Proper middleware support
- Can run multiple workers per machine

**Cons:**
- Significant codebase refactoring
- Streaming response handling still complex

---

### Option 3: Hybrid Approach (Recommended)

**Feasibility:** 7/10 - Best Balance

**Architecture:**
- Keep current per-user subprocess spawning
- Fix the working directory issue (use absolute paths)
- Add a thin load balancer/router service
- Token → Backend server mapping in Redis or in-memory table

**Changes Required:**
1. Remove `os.chdir()`, use absolute paths throughout
2. Implement proper HTTP streaming (Content-Length or chunks)
3. Add load balancer that:
   - Maintains token → (host:port) mapping
   - Spawns/manages backend processes
   - Routes requests based on token
4. Add health checks for spawned backends

**Effort:** 30-40 hours

**Pros:**
- Minimal changes to core logic
- Maintains isolation between user sessions
- Can spawn/kill backends dynamically
- Compatible with Docker containerization

**Cons:**
- Still maintains one process per user
- More complex deployment

---

## Quick Wins (Immediate Improvements)

| Fix | Time | Impact | Location |
|-----|------|--------|----------|
| Replace `os.chdir()` with absolute paths | 2-3 hrs | Enables thread-safety | `server/run_server.py:313`, `server/multi_node.py` |
| Add `Content-Length` headers to responses | 2-3 hrs | Proxy compatibility | `server/run_server.py:107-136` |
| Fix naive port allocation | 1 hr | Prevents port collisions | `multi_user/http_multi_user_system.py:86` |

---

## Code References Summary

| Issue | File | Lines | Severity |
|-------|------|-------|----------|
| Global module state | `server/init_first.py` | 6-46 | CRITICAL |
| `os.chdir()` in request handling | `server/run_server.py` | 313 | CRITICAL |
| Custom EOF streaming | `client/exec_utils.py` | 108-120, 439-445 | CRITICAL |
| Per-user subprocess spawning | `multi_user/http_multi_user_system.py` | 78-86 | HIGH |
| Naive port allocation | `multi_user/http_multi_user_system.py` | 86 | HIGH |
| Hardcoded localhost | `client/init_firts.py` | 35 | LOW |

---

## Recommendations

**For Small Scale (< 50 concurrent users):**
- Implement Option 3 (hybrid with load balancer)
- Estimated time: 30-40 hours

**For Medium Scale (50-500 users) or Production:**
- Implement Option 2 (WSGI migration)
- Estimated time: 60-80 hours

**Immediate Actions:**
- Fix the `os.chdir()` issue to enable basic thread-safety
- Replace `/*EOF*/` protocol with Content-Length headers
- These allow testing with simple reverse proxy setup

---

## WSGI Migration Example

Current pattern (not WSGI compatible):
```python
class ReqHandler(BaseHTTPRequestHandler):
    def do_POST(self):
        os.chdir(nodes_dir)  # BAD: affects all threads
        global token          # BAD: module-level state
        ...
```

Target pattern (Flask/FastAPI):
```python
@app.route('/api/command', methods=['POST'])
def handle_command():
    session = get_request_session()  # Request-scoped
    runner = get_runner_for_session(session)
    runner.execute(request.json, base_path=session.work_dir)  # Absolute paths
    return Response(generate_output(), content_type='application/json')
```

---

*Analysis generated: 2026-01-25*
