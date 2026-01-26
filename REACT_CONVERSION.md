# Plan: Convert DUI2 Frontend to React

## Overview

Convert the DUI2 Qt/PySide frontend (~10,000 lines Python, 40+ components) to a modern React/TypeScript application while keeping the existing Python backend API mostly unchanged.

**Scope:** Full frontend replacement
**Target:** Web app + Electron compatibility
**Timeline Estimate:** 18-20 weeks

---

## Technology Stack

| Layer | Technology | Justification |
|-------|------------|---------------|
| Framework | React 18 + TypeScript 5 | Type safety, ecosystem |
| Build | Vite | Fast HMR, modern bundling |
| UI Components | **Ant Design** | Pre-built scientific/data components |
| State | Zustand | Simpler than Redux, good TS support |
| Canvas/Images | **Pixi.js** | WebGL-accelerated 2D rendering |
| Forms | React Hook Form + Zod | Type-safe validation |
| Data Fetching | TanStack Query | Caching, streaming support |
| Tables | TanStack Table | Sorting, virtualization |
| Desktop | Electron (optional) | Cross-platform desktop |
| Testing | Vitest + Playwright | Unit + E2E |

---

## Project Structure

```
dui2-react/
├── src/
│   ├── api/                    # Backend communication
│   │   ├── client.ts           # HTTP client with streaming
│   │   ├── hooks/              # React Query hooks
│   │   └── types.ts            # API types
│   ├── components/
│   │   ├── layout/             # MainLayout, Splitter, Tabs
│   │   ├── workflow/           # WorkflowTree, WorkflowNode
│   │   ├── imageViewer/        # ImageViewer, Overlays, Controls
│   │   ├── parameters/         # 22+ parameter forms
│   │   ├── outputs/            # LogViewer, HtmlReport
│   │   └── fileBrowser/        # FileBrowser dialog
│   ├── store/                  # Zustand stores
│   ├── workers/                # Web Workers (image decompression)
│   ├── utils/                  # Image processing, color maps
│   └── types/                  # TypeScript definitions
├── electron/                   # Electron main process (optional)
└── tests/
```

---

## Migration Phases

### Phase 1: Foundation (Weeks 1-3)
**Goal:** Project setup and API layer

- [ ] Initialize Vite + React + TypeScript + Ant Design
- [ ] Create HTTP client with `/*EOF*/` streaming protocol support
- [ ] Implement zlib decompression (pako library)
- [ ] Build React Query hooks for all endpoints
- [ ] Define TypeScript interfaces for nodes, images, parameters

**Key file to reference:** `src/dui2/client/exec_utils.py` (API patterns)

### Phase 2: Core UI Shell (Weeks 4-5)
**Goal:** Application layout matching Qt structure

- [ ] Main layout with resizable splitters (Ant Design Splitter)
- [ ] Sidebar with workflow controls
- [ ] Tab panel for outputs (Image/Log/HTML/3D)
- [ ] Zustand stores for workflow and UI state
- [ ] "Next step" command buttons

**Key file to reference:** `src/dui2/client/q_object.py` (layout orchestration)

### Phase 3: Parameter Forms (Weeks 6-8)
**Goal:** All 22+ DIALS parameter widgets

- [ ] Base parameter input components (text, number, select, checkbox)
- [ ] ImportForm, FindSpotsForm, IndexForm, RefineForm, IntegrateForm
- [ ] ScaleForm, SymmetryForm, CosymForm, ExportForm, MergeForm
- [ ] MaskForm, FilterForm, CombineForm, OptionalCommandSelector
- [ ] Advanced Parameters panel with Phil schema parsing
- [ ] Form validation with Zod

**Key file to reference:** `src/dui2/client/simpler_param_widgets.py` (form definitions)

### Phase 4: Workflow Tree (Weeks 9-10)
**Goal:** DAG visualization

- [ ] SVG-based node rendering with status colors
- [ ] Bezier curve connections between nodes
- [ ] Node click handling (select, copy, hide)
- [ ] Arrow styling options
- [ ] Zoom/pan support

**Key file to reference:** `src/dui2/client/gui_utils.py` (TreeDirScene, Bezier curves)

### Phase 5: Image Viewer (Weeks 11-14) ⚠️ CRITICAL PATH
**Goal:** Port the most complex component using Pixi.js

**Week 11 - Core Canvas:**
- [ ] Pixi.js application setup
- [ ] Basic image rendering from NumPy-like data
- [ ] Zoom/pan controls with viewport management

**Week 12 - Image Loading:**
- [ ] Web Worker for zlib decompression
- [ ] Full image loading
- [ ] Slice-based progressive loading
- [ ] Image caching

**Week 13 - Overlays:**
- [ ] Reflection markers (boxes + crosshairs)
- [ ] Beam center indicator
- [ ] Mask visualization (untrusted regions)
- [ ] Temporary mask drawing (rect, circle, polygon)

**Week 14 - Controls:**
- [ ] Palette selection (grayscale, heat, invert)
- [ ] Min/max intensity sliders
- [ ] Threshold parameter menu
- [ ] HKL display toggle
- [ ] Resolution display on hover

**Key file to reference:** `src/dui2/client/img_view.py` (1,644 lines)

### Phase 6: Output Panels (Weeks 15-16)
**Goal:** Output visualization

- [ ] Real-time log viewer with streaming
- [ ] HTML report viewer (iframe)
- [ ] Reindex solutions table (sortable, selectable)
- [ ] Reciprocal lattice launcher

**Key file to reference:** `src/dui2/client/outputs.py`

### Phase 7: File Browser (Week 17)
**Goal:** Remote file navigation

- [ ] Directory listing from server
- [ ] Breadcrumb navigation
- [ ] Template pattern generation
- [ ] File filtering

**Key file to reference:** `src/dui2/client/file_nav_utils.py`

### Phase 8: Integration & Polish (Weeks 18-20)
**Goal:** Production readiness

- [ ] Full integration testing
- [ ] Electron packaging (optional)
- [ ] Keyboard shortcuts
- [ ] Error handling and notifications
- [ ] Performance optimization
- [ ] E2E tests with Playwright

---

## API Abstraction Layer

Keep backend API mostly unchanged, but wrap in abstraction for future improvements:

```typescript
// src/api/client.ts
class DUI2ApiClient {
  // JSON requests
  async getJson<T>(cmd: string[], nodeId?: number): Promise<T>;

  // Binary image data (zlib compressed)
  async getImage(imageNum: number, nodeId: number): Promise<Float64Array>;

  // Streaming with /*EOF*/ protocol
  async stream(cmd: string[], onLine: (line: string) => void): Promise<void>;

  // Command execution (POST)
  async executeCommand(cmd: string, nodeId: number, onOutput: OutputCallback): Promise<void>;
}
```

**Future improvements** (not in scope, but design for):
- WebSocket for real-time updates (replace `/*EOF*/` polling)
- REST-ful endpoint structure
- OpenAPI specification

---

## Risk Mitigations

| Risk | Mitigation |
|------|------------|
| Image viewer performance | Use Pixi.js WebGL, Web Workers, progressive loading |
| Streaming protocol edge cases | Comprehensive integration tests against real backend |
| Form complexity (22+ forms) | Generate from Phil schemas where possible, strong typing |
| Electron packaging | Design web-first, add Electron shell later |

---

## Verification Plan

1. **Unit tests:** API client, image processing utilities, Zustand stores
2. **Component tests:** Each parameter form, tree interactions
3. **Integration tests:** Form → API → Backend round-trip
4. **E2E tests:** Complete workflow: Import → Find Spots → Index → Integrate → Export
5. **Manual testing:** Compare side-by-side with Qt version for feature parity

---

## Files to Reference During Implementation

| Component | Qt Source File | Lines |
|-----------|---------------|-------|
| Main orchestration | `client/q_object.py` | 1,637 |
| Image viewer | `client/img_view.py` | 1,644 |
| Image threading | `client/img_view_threads_n_menus.py` | 832 |
| API/HTTP | `client/exec_utils.py` | 706 |
| Parameter forms | `client/simpler_param_widgets.py` | 2,280 |
| Tree/widgets | `client/gui_utils.py` | 1,168 |
| Output panels | `client/outputs.py` | 801 |
| File browser | `client/file_nav_utils.py` | 448 |
| Reindex table | `client/reindex_table.py` | 338 |
