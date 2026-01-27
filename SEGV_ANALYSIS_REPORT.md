# DUI2 Segmentation Fault & Threading Analysis Report

## Executive Summary

This report documents critical issues in the DUI2 client code that cause segmentation faults (SEGV) and undefined behavior. The primary causes are:

1. **Qt threading violations** - GUI updates from worker threads
2. **Missing `Qt.QueuedConnection`** on all worker→UI signal connections
3. **Unsafe memory handling** - numpy arrays from freed buffers
4. **Thread lifecycle issues** - threads not properly waited/cleaned up

---

## Critical Issues

### 1. Typo Causing AttributeError

**File:** `src/dui2/client/img_view.py:901`

```python
self.my_scene.self.draw_b_center = True  # WRONG - double 'self'
```

**Should be:**
```python
self.my_scene.draw_b_center = True
```

**Impact:** AttributeError is caught silently, but the beam center flag never gets set, contributing to the flicker bug.

---

### 2. Thread Cleanup Without Waiting

**File:** `src/dui2/client/img_view.py:504-517`

```python
def add_2_thread_list_n_review(self, new_thread):
    if len(self.load_thread_list) > 20:
        for num, single_thread in enumerate(self.load_thread_list[0:-10]):
            if single_thread.isRunning():
                try:
                    single_thread.quit()
                    #single_thread.wait()  # COMMENTED OUT!
                except AttributeError:
                    logging.info("no need to quit...")

    if len(self.load_thread_list) > 60:
        del self.load_thread_list[0:-45]  # Deletes running threads!
```

**Problems:**
- `quit()` signals thread to stop but doesn't wait
- Thread continues running after reference deleted
- Thread may emit signals to destroyed receivers
- Classic use-after-free pattern

**Fix:** Uncomment `wait()` and ensure threads complete before deletion.

---

### 3. Unsafe Numpy Array from Buffer

**File:** `src/dui2/client/img_view_threads_n_menus.py:155-163`

```python
def emit_n_end(self, byte_json):
    try:
        d1d2_n_arr1d = np.frombuffer(byte_json, dtype=float)  # VIEW, not copy!
        d1 = int(d1d2_n_arr1d[0])
        d2 = int(d1d2_n_arr1d[1])
        np_array_out = d1d2_n_arr1d[2:].reshape(d1, d2)
    except TypeError:
        np_array_out = None
```

**Also at:** `img_view_threads_n_menus.py:217-229`

**Problem:** `np.frombuffer()` creates a read-only **view** of the buffer, not a copy. When `byte_json` is garbage collected, the numpy array points to freed memory.

**Fix:**
```python
d1d2_n_arr1d = np.frombuffer(byte_json, dtype=float).copy()
```

---

### 4. QTimer Without Parent

**File:** `src/dui2/client/img_view.py:491`

```python
QTimer.singleShot(4000, self.try_2_un_zoom)  # No parent!
```

**Problem:** If `DoImageView` is destroyed before 4 seconds elapse, the timer fires on a deleted object.

**Fix:** Use timer with parent or cancel on destruction.

---

## Qt Threading Violations

### The Rule

**Qt requires all GUI operations to happen on the main thread.**

When worker threads emit signals connected to slots that update UI, the connection must use `Qt.QueuedConnection` to marshal the call to the main thread via Qt's event loop.

### Current Pattern (WRONG)

```python
# Worker thread
class LoadFullImage(QThread):
    image_loaded = Signal(tuple)
    def run(self):
        data = load_image(...)
        self.image_loaded.emit(data)  # Emitted from worker thread

# Connection WITHOUT Qt.QueuedConnection
load_thread.image_loaded.connect(self.new_full_img)  # DANGEROUS!

# Slot executes IN WORKER THREAD, updates GUI directly
def new_full_img(self, data):
    self.refresh_pixel_map()  # Updates QGraphicsScene - VIOLATION!
```

### Correct Pattern

```python
from PySide2.QtCore import Qt
load_thread.image_loaded.connect(self.new_full_img, Qt.QueuedConnection)
```

---

## Complete List of Threading Violations

### Chain 1: LoadFullImage → QGraphicsScene

| Step | Location | Operation |
|------|----------|-----------|
| Worker emits | `img_view_threads_n_menus.py:92` | `self.image_loaded.emit(...)` |
| Connection | `img_view.py:963` | `load_full_image_thread.image_loaded.connect(self.new_full_img)` |
| Slot | `img_view.py:942-947` | `self.refresh_pixel_map()` |
| UI Update | `img_view.py:856-900` | `self.my_scene.refresh_imgs()` → `scene.clear()`, `scene.addPixmap()` |

### Chain 2: LoadSliceImage → QGraphicsScene + QLabel

| Step | Location | Operation |
|------|----------|-----------|
| Worker emits | `img_view_threads_n_menus.py:232-239` | `self.slice_loaded.emit(...)` |
| Connection | `img_view.py:1194-1199` | `load_slice_image_thread.slice_loaded.connect(self.new_slice_img)` |
| Slot | `img_view.py:1100-1138` | `self.refresh_pixel_map()`, `self.l_stat.load_finished()` |
| UI Update | `img_view.py:815-902` | Scene operations |
| UI Update | `outputs.py:340-344` | `QLabel.setText()`, `QLabel.setStyleSheet()` |

### Chain 3: LoadFullMaskImage → QGraphicsScene

| Step | Location | Operation |
|------|----------|-----------|
| Worker emits | `img_view_threads_n_menus.py:66` | `self.image_loaded.emit(...)` |
| Connection | `img_view.py:976` | `load_full_mask_image_thread.image_loaded.connect(self.new_full_mask_img)` |
| Slot | `img_view.py:949-951` | `self.refresh_pixel_map()` |

### Chain 4: LoadSliceMaskImage → QGraphicsScene + QLabel

| Step | Location | Operation |
|------|----------|-----------|
| Worker emits | `img_view_threads_n_menus.py:164-173` | `self.slice_loaded.emit(...)` |
| Connection | `img_view.py:1217-1222` | `load_slice_mask_image_thread.slice_loaded.connect(self.new_slice_mask_img)` |
| Slot | `img_view.py:1140-1174` | `self.refresh_pixel_map()`, `self.l_stat.load_finished()` |

### Chain 5: LoadFiles → QProgressBar

| Step | Location | Operation |
|------|----------|-----------|
| Worker emits | `outputs.py:130-131` | `self.progressing.emit(percent)` |
| Connection | `outputs.py:244` | `new_load_thread.progressing.connect(self.p_bar_pos)` |
| Slot | `outputs.py:249-251` | `self.main_obj.window.progressBar.setValue(in_pos)` |

### Chain 6: ReqDirList → QListWidget + QLabel

| Step | Location | Operation |
|------|----------|-----------|
| Worker emits | `file_nav_utils.py:234` | `self.ended.emit(dir_list)` |
| Connection | `file_nav_utils.py:349` | `self.refresh_qthread.ended.connect(self.done_requesting)` |
| Slot | `file_nav_utils.py:369-378` | `self.lst_vw.enter_list()`, `self.status_label.setText()` |

### Chain 7: Nested Workers (Double Violation)

**File:** `img_view_threads_n_menus.py:145-150`

```python
# Inside LoadSliceMaskImage.run() - ALREADY in worker thread
self.r_time_req = get_request_real_time(...)
self.r_time_req.prog_new_stat.connect(self.emit_progr)  # NO Qt.QueuedConnection
self.r_time_req.load_ended.connect(self.emit_n_end)     # NO Qt.QueuedConnection
self.r_time_req.start()
```

Creates a worker thread **from within** another worker thread, with unqueued signal connections.

---

## The Dangerous Method: refresh_pixel_map()

This method is called from multiple worker thread slots and performs extensive QGraphicsScene operations:

**File:** `src/dui2/client/img_view.py:815-902`

```python
def refresh_pixel_map(self):
    # ... numpy operations ...

    # Line 856-865: Updates scene with reflection rectangles
    self.my_scene(new_pixmap, self.r_list0, ...)

    # Line 898-900: More scene updates
    new_m_pixmap = QPixmap.fromImage(q_img)
    self.my_scene.add_mask_pixmap(new_m_pixmap)
    self.my_scene.refresh_imgs()
    self.my_scene.self.draw_b_center = True  # TYPO: double self
```

**refresh_imgs() performs:**

**File:** `src/dui2/client/img_view.py:284-309`

```python
def refresh_imgs(self):
    self.overlay_pen1 = QPen(...)
    self.draw_ref_rect()              # Calls scene.clear() + addPixmap()
    for refl in self.refl_list:
        n_text = self.addSimpleText(...)  # QGraphicsScene method
        n_text.setPos(refl["x"], refl["y"])
    self.draw_temp_mask()
```

**draw_ref_rect() performs:**

**File:** `src/dui2/client/img_view.py:139-186`

```python
def draw_ref_rect(self):
    self.clear()                      # CLEARS ENTIRE SCENE
    self.addPixmap(self.curr_pixmap)  # Adds pixmap
    self._multi_rect_item = MultiRectItem(...)
    self.addItem(self._multi_rect_item)
```

---

## Summary Table

| Priority | Issue | File:Line | Fix |
|----------|-------|-----------|-----|
| **CRITICAL** | Double `self` typo | `img_view.py:901` | Remove extra `.self` |
| **CRITICAL** | Missing Qt.QueuedConnection | `img_view.py:963,976,1194,1217` | Add connection type |
| **CRITICAL** | Missing Qt.QueuedConnection | `outputs.py:242-244` | Add connection type |
| **CRITICAL** | Missing Qt.QueuedConnection | `file_nav_utils.py:349` | Add connection type |
| **CRITICAL** | Missing Qt.QueuedConnection | `img_view_threads_n_menus.py:148-149,210-211` | Add connection type |
| **HIGH** | Threads not waited | `img_view.py:510` | Uncomment `.wait()` |
| **HIGH** | Numpy view not copied | `img_view_threads_n_menus.py:157,219` | Add `.copy()` |
| **HIGH** | Thread list deletion | `img_view.py:515-517` | Wait before delete |
| **MEDIUM** | QTimer without parent | `img_view.py:491` | Add parent or cleanup |

---

## Files Requiring Changes

| File | Issues | Estimated Fixes |
|------|--------|-----------------|
| `img_view.py` | Threading, typo, thread cleanup | ~12 changes |
| `img_view_threads_n_menus.py` | Threading, numpy copy | ~6 changes |
| `outputs.py` | Threading | ~4 changes |
| `file_nav_utils.py` | Threading | ~2 changes |
| `exec_utils.py` | Thread lifecycle | ~3 changes |

---

## Recommended Fix Order

1. **Immediate:** Fix double `self` typo at `img_view.py:901`
2. **Immediate:** Add `.copy()` to numpy frombuffer calls
3. **High Priority:** Add `Qt.QueuedConnection` to all worker→UI signal connections
4. **High Priority:** Uncomment `wait()` calls and implement proper thread cleanup
5. **Medium:** Parent all QTimer objects

---

## Verification

After fixes, test with:
1. Rapid image navigation (prev/next quickly)
2. Moving mouse over image while loading
3. Multiple simultaneous operations (load + zoom + pan)
4. Closing viewer while images loading
5. Running under thread sanitizer if available

---

*Report generated: 2026-01-27*
