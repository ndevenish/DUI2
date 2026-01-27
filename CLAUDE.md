# CLAUDE.md - DUI2 Codebase Guide

## What This Project Is

**DUI2** (DIALS User Interface 2) is a Python/Qt GUI for the DIALS crystallography framework. It wraps 30+ DIALS command-line tools in an interactive interface for processing X-ray diffraction data.

**Primary use:** Scientists processing crystallographic data at facilities like Diamond Light Source.

---

## Quick Start

```bash
# Run locally (recommended mode)
python src/run_dui2.py

# Or if installed via pip/conda
dui2
```

---

## Architecture

```
┌─────────────────┐     HTTP/JSON      ┌─────────────────┐
│  Qt GUI Client  │ ◄───(zlib)───────► │  Python Server  │
│  (PySide2/6)    │                    │  (ThreadingTCP) │
└─────────────────┘                    └────────┬────────┘
                                                │
                                       subprocess.Popen
                                                │
                                       ┌────────▼────────┐
                                       │  DIALS Commands │
                                       │  (dials.import, │
                                       │   dials.index,  │
                                       │   etc.)         │
                                       └─────────────────┘
```

**Three deployment modes:**
1. `all_local_all_ram.py` - Single process, recommended
2. `only_client.py` + `only_server.py` - Separate processes
3. `multi_user/` - Auth server spawning per-user backends

---

## Key Directories

```
src/dui2/
├── client/                    # GUI code
│   ├── q_object.py            # Main window (MainObject class)
│   ├── img_view.py            # Image viewer (1644 lines)
│   ├── img_view_threads_n_menus.py
│   ├── exec_utils.py          # HTTP request handling
│   ├── simpler_param_widgets.py # DIALS parameter widgets (2280 lines)
│   └── init_firts.py          # Client init (NOTE: typo in filename)
├── server/
│   ├── run_server.py          # HTTP server
│   ├── multi_node.py          # Command execution engine (1125 lines)
│   ├── data_n_json.py         # DIALS parameter loading
│   └── init_first.py          # Server init
├── shared_modules/
│   ├── qt_libs.py             # Qt abstraction (PySide2/6 compat)
│   ├── format_utils.py        # Utilities
│   └── _version.py            # Version: 2026.1.12
└── multi_user/                # Multi-user auth system
    ├── http_multi_user_system.py
    └── sever_side.py          # (NOTE: typo in filename)
```

---

## Critical Issues to Know

### 1. Security: `eval()` Usage (CRITICAL)

**File:** `src/dui2/server/data_n_json.py:298, 334`
```python
params = eval(right_side)  # Remote code execution risk
```
**Fix:** Replace with `ast.literal_eval()` or JSON parsing.

### 2. Bare Exception Handler

**File:** `src/dui2/server/data_n_json.py:41`
```python
except:  # Catches ALL exceptions
```
**Fix:** Use `except ImportError:` specifically.

### 3. Global State Anti-Pattern

**Files:** `client/init_firts.py`, `server/init_first.py`

Both use extensive `global` declarations making code hard to test and not thread-safe.

### 4. `os.chdir()` in Request Handling

**File:** `src/dui2/server/run_server.py:313`
```python
os.chdir(nodes_dir)  # Changes process-wide state
```
**Problem:** Breaks multi-threading. Use absolute paths instead.

### 5. Qt Threading Violations (SEGV Risk)

**Files:** `client/img_view.py`, `client/img_view_threads_n_menus.py`, `client/outputs.py`

Worker threads emit signals connected to slots that directly update QGraphicsScene and QWidgets **without `Qt.QueuedConnection`**. This violates Qt's threading model and causes segmentation faults.

**Example violation chain:**
```python
# Worker thread emits signal
load_thread.image_loaded.connect(self.new_full_img)  # NO Qt.QueuedConnection!

# Slot updates GUI from worker thread - VIOLATION
def new_full_img(self, data):
    self.my_scene.refresh_imgs()  # QGraphicsScene operations
```

**Fix:** Add `Qt.QueuedConnection` to all worker→UI signal connections.

See `SEGV_ANALYSIS_REPORT.md` for complete analysis.

---

## Active Bug: Beam Center Indicator Flicker

**Symptom:** Beam center indicator disappears for 1-2 seconds when mouse moves.

**Root Cause:** Race condition in `src/dui2/client/img_view.py`

1. `mouseMoveEvent()` (line 320) calls `draw_ref_rect()` (line 339)
2. `draw_ref_rect()` calls `self.clear()` (line 141) - erases everything
3. Beam center only redrawn by 500ms timer (line 137)
4. Timer already reset its flag → beam stays gone

**Fix locations:**
- Line 339: Don't clear entire scene, or immediately redraw beam after clear
- Line 187-191: Timer logic resets flag too aggressively
- Line 901: Typo `self.my_scene.self.draw_b_center` (double `self`)

---

## Code Patterns to Watch

### HTTP Communication

Requests use URL-encoded params, responses use zlib-compressed JSON with `/*EOF*/` delimiter:
```python
# Client side (exec_utils.py)
if '/*EOF*/' in line_str:
    break
```
This non-standard streaming breaks reverse proxies.

### Qt Signal/Slot Threading

GUI updates via signals:
```python
self.load_ended.emit(data)  # From worker thread
```
Never update Qt widgets directly from non-main threads.

### DIALS Parameter Loading

Parameters loaded from DIALS Phil schemas at runtime:
```python
# data_n_json.py
from dials.command_line.find_spots import phil_scope
```
Widgets generated dynamically from these schemas.

---

## Common Tasks

### Adding a New DIALS Command

1. Add Phil scope import in `server/data_n_json.py`
2. Create parameter widget in `client/simpler_param_widgets.py`
3. Add to command list in `server/multi_node.py`

### Running Tests

```bash
cd src/dui2/client/tests
python test_connect_get.py  # Requires server running on :45678
```
Note: Tests are integration tests requiring a running server.

---

## Tech Stack

| Component | Technology |
|-----------|------------|
| Language | Python 3.7+ |
| GUI | PySide2 or PySide6 (Qt) |
| HTTP | `http.server`, `requests` |
| Data | HDF5 (h5py), JSON (zlib) |
| Crystallography | DIALS, libtbx.phil |

---

## Code Quality Summary

**Overall: 4.3/10**

| Area | Score | Notes |
|------|-------|-------|
| Security | 3/10 | `eval()`, bare excepts |
| Error Handling | 3/10 | Silent failures |
| Testing | 2/10 | Minimal coverage |
| Style | 6/10 | Inconsistent naming |
| Docs | 5/10 | Good README, sparse docstrings |

---

## Files That Need Most Attention

| File | Lines | Issues |
|------|-------|--------|
| `server/data_n_json.py` | ~350 | `eval()` security, bare except |
| `client/img_view.py` | 1644 | **SEGV**: Threading violations, beam center bug, typo line 901 |
| `client/img_view_threads_n_menus.py` | 832 | **SEGV**: Missing Qt.QueuedConnection, unsafe numpy |
| `client/outputs.py` | 801 | **SEGV**: Threading violations in progress updates |
| `client/init_firts.py` | ~100 | Global variables, filename typo |
| `client/exec_utils.py` | ~700 | Silent failures, magic numbers |
| `server/multi_node.py` | 1125 | Large, complex workflow logic |

---

## Proxy/Scaling Barriers

If putting behind nginx/WSGI:

1. **`os.chdir()`** - Must use absolute paths
2. **`/*EOF*/` streaming** - Must use Content-Length headers
3. **Global state** - Must refactor to request-scoped
4. **Per-user subprocess spawning** - Needs proper port management

See `PROXY_MIGRATION_ANALYSIS.md` for full details.

---

## Filename Typos

- `client/init_firts.py` → should be `init_first.py`
- `multi_user/sever_side.py` → should be `server_side.py`

---

## Related Analysis Documents

- `SEGV_ANALYSIS_REPORT.md` - Detailed segmentation fault and threading violation analysis
- `PROXY_MIGRATION_ANALYSIS.md` - Analysis of putting backend behind reverse proxy
- `CODE_ANALYSIS_REPORT.md` - General code quality assessment
