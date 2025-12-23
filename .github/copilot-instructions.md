# Video Anomaly Detection — AI Agent Instructions

## Project Overview
This is a **YOLOv5-based video anomaly detection system** with multiple specialized detection models (vandalism, crowd pushing, fighting, fires, accidents, weapons, shoplifting, large crowds). The architecture consists of:
- A Flask web UI (`app.py`) that provides a user interface for running detections
- Task-specific detection scripts that wrap YOLOv5 inference with custom logic
- Pre-trained model weights stored at the repo root (`.pt` files)
- YOLOv5 utilities for image/video loading, model inference, NMS, and visualization

## Quick Start (Windows PowerShell)

### 1. Setup Environment
```powershell
# Create and activate virtual environment
python -m venv .venv
.\.venv\Scripts\Activate.ps1

# Upgrade pip
python -m pip install --upgrade pip

# Install dependencies
pip install -r requirements.txt

# For GPU support (optional), use PyTorch wheels from https://pytorch.org
# Example CUDA 11.8:
# pip install torch torchvision --index-url https://download.pytorch.org/whl/cu118
```

### 2. Run Flask Web UI (Recommended for Testing)
```powershell
python app.py
# Opens at http://127.0.0.1:5000
```
The UI allows users to:
- Login/register with username and password (SQLite stored in `user_data.db`)
- Select a test image/video from dropdowns
- Click buttons to run specific anomaly detection models (vandalism, crowd, fighting, fire, accident, weapon, shoplifting, large_crowd)
- View detection results displayed in browser

### 3. Run Individual Detection Scripts
```powershell
# Generic detection on image/video
python detect.py --weights crowd_pushing.pt --source static/testcrowd_pushing/video.mp4 --imgsz 640

# Specific anomaly detectors (vandalism, fighting, etc.)
# These read temp.txt for the source path and run with their own defaults:
Set-Content -Path temp.txt -Value "static/testvandalism/test.jpg"
python vandalism.py

# Webcam detection (0 = default webcam)
python detect.py --weights crowd_pushing.pt --source 0

# Video file
python detect.py --weights fighting.pt --source path/to/video.mp4
```

### 4. Validate Models
```powershell
python val.py --weights crowd_pushing.pt --data data/coco128.yaml --img 640 --batch-size 32
```

## Critical Architecture & Patterns

### Core Data Flow
1. **Web UI Layer**: `app.py` Flask endpoints (`/Live1`–`/Live8`) accept file uploads → write path to `temp.txt` → invoke task script via `os.system()`
2. **Task Scripts**: `vandalism.py`, `crowd_pushing.py`, etc. read `temp.txt` at startup (lines like `f = open('temp.txt', 'r')`) → parse CLI args → call YOLOv5 inference
3. **Inference Engine**: Modified YOLOv5 `detect.py` loads model, processes frames, applies NMS, annotates output → saves to `runs/detect/`
4. **Optional Integrations**: Some scripts (e.g., `vandalism.py`) send Telegram alerts via `telepot` on positive detections

### Key Files & Their Roles

| File | Purpose |
|------|---------|
| `app.py` | Flask web UI; routes handle login, file upload, script invocation |
| `detect.py` | Generic YOLOv5 detection; default weights = `crowd_pushing.pt` |
| `val.py` | Model validation/evaluation on datasets |
| `vandalism.py`, `crowd_pushing.py`, `fighting.py`, etc. | Task-specific wrappers; read `temp.txt`, customize defaults, add domain logic (e.g., Telegram alerts) |
| `models/yolo.py` | YOLOv5 model architecture (DetectMultiBackend wraps this) |
| `utils/general.py` | **Critical**: Contains `check_requirements()` which asserts `requirements.txt` exists; also defines logging, device selection, file I/O helpers |
| `utils/dataloaders.py` | Image/video/webcam data loaders (LoadImages, LoadStreams, etc.) |
| `utils/plots.py` | Visualization: Annotator class for drawing bboxes, class labels, confidence scores |
| `templates/`, `static/` | HTML/CSS for web UI; test images/videos go under `static/test*/` |

### Paths & Conventions

- **Model weights**: Stored at repo root (e.g., `crowd_pushing.pt`, `vandalism.pt`). Scripts often default to these.
- **Test data**: Must exist under `static/test{task}/` for web UI dropdowns to populate (e.g., `static/testvandalism/`, `static/testcrowd_pushing/`).
- **Output runs**: Saved to `runs/detect/exp/` (or `exp0`, `exp1`, etc., auto-incremented).
- **Temp file**: `temp.txt` is written by web UI and read by task scripts. **Do not delete during execution.**
- **Logs**: YOLOv5 logs to console and uses `LOGGER` from `utils.general` for structured output.

### Script Invocation Pattern

Each task script (`vandalism.py`, `fighting.py`, etc.) follows this pattern:
```python
# 1. Read temp.txt for source path
f = open('temp.txt', 'r')
File = f.read()
f.close()

# 2. Parse arguments and apply defaults
opt = parse_opt(File)  # File is passed as source

# 3. Call main(opt) which invokes run(**vars(opt))
main(opt)
```

The web app orchestrates this by:
```python
# (in app.py route handlers)
f = open('temp.txt', 'w')
f.write('static/testweapon/file.jpg')  # write chosen file
f.close()
os.system('python weapon_detection.py')  # invoke subprocess
```

### Windows-Specific Patching
Several files patch `pathlib.PosixPath` to `WindowsPath`:
```python
import pathlib
temp = pathlib.PosixPath
pathlib.PosixPath = pathlib.WindowsPath
```
This ensures cross-platform path handling. Already applied in codebase; no action needed.

## Development Workflow

### Adding a New Detection Model
1. Train/export a YOLOv5 model and place the `.pt` file at repo root (e.g., `my_model.pt`)
2. Copy an existing task script (e.g., `vandalism.py`) and rename it
3. Update the `parse_opt()` function to point to your weights:
   ```python
   parser.add_argument('--weights', nargs='+', type=str, default=ROOT / 'my_model.pt', ...)
   ```
4. Customize domain logic (e.g., alerts, hardware integration) in the detection loop
5. Add a new route in `app.py` following the `/Live1`–`/Live8` pattern
6. Add corresponding HTML button and file selector in `templates/userlog.html`
7. Create a test directory under `static/test_my_model/` and populate with sample images/videos

### Running Headless (No GUI)
If you're on a server without a display:
```powershell
# Option 1: Use opencv-python-headless
pip install opencv-python-headless --force-reinstall

# Option 2: Run with --nosave --view-img=False flags (disabled by default)
python detect.py --weights my_model.pt --source video.mp4 --nosave
```

### Debugging Tips
- **Check `requirements.txt` exists**: Scripts call `check_requirements()` which asserts it at repo root. Missing file causes immediate failure.
- **Verify model weights exist**: Confirm `.pt` file is readable (`os.access(path, os.R_OK)`).
- **Test data in static dirs**: Ensure `static/testX/` directories exist with actual image/video files.
- **GPU availability**: Check `torch.cuda.is_available()` and `nvidia-smi` on CUDA-enabled machines.
- **Serial/Hardware integration**: If `serial_test.Send()` fails, hardware likely not connected; script gracefully falls back.
- **Telegram integration**: If `telepot` fails to send messages, check bot token and chat ID in code (e.g., `vandalism.py` line 30).

## Performance Notes
- **Default image size**: 640×640 pixels (can adjust with `--imgsz`)
- **Confidence threshold**: 0.45 (default in task scripts; adjust with `--conf-thres`)
- **NMS IoU threshold**: 0.45 (adjust with `--iou-thres`)
- **GPU inference**: ~10–50 ms per frame (depends on model size and GPU)
- **CPU inference**: ~200–500 ms per frame (much slower; use GPU when available)
- **Batch processing**: Currently set to batch_size=1; can increase for images but not videos

## External Dependencies & Integration Points
- **PyTorch**: Core inference engine; versions must match CUDA/cuDNN if using GPU
- **OpenCV (cv2)**: Image loading, video I/O, window display
- **Flask**: Web UI server and routing
- **Telepot**: Telegram bot integration (optional; only in `vandalism.py`)
- **Serial (pyserial implied)**: Hardware communication via `serial_test.Send()` (optional)
- **SQLite3** (built-in): User authentication database in `app.py`

## Common Errors & Solutions

| Error | Cause | Fix |
|-------|-------|-----|
| `AssertionError: .../requirements.txt not found` | Missing `requirements.txt` at repo root | Create file with package list; repo now includes one |
| `ModuleNotFoundError: No module named 'torch'` | PyTorch not installed or wrong env | `pip install torch` with correct CUDA variant from pytorch.org |
| `cv2.error: (…) error: (-5:Bad argument)` in `cv2.imshow()` | Running headless without display | Use `opencv-python-headless` or run with `--nosave` |
| `FileNotFoundError: 'static/test*/...'` | Test image/video missing | Create `static/testX/` dirs and populate with actual files |
| `ConnectionError` (Telegram) | Bot token invalid or chat ID wrong | Update token/ID in script (e.g., line 30 of `vandalism.py`) |
| Model inference very slow | CPU fallback (no GPU detected) | Ensure CUDA is installed, check `nvidia-smi`, reinstall PyTorch for GPU |

## Testing Checklist
- [ ] `python app.py` runs and Flask UI opens at http://127.0.0.1:5000
- [ ] Can login with a registered account (or register new one)
- [ ] Can select a test image from dropdown and run detection
- [ ] Detection results display in browser (annotated image/video)
- [ ] Console shows inference time, confidence scores, class predictions
- [ ] Output saved to `runs/detect/expN/` with annotated `.mp4` files
- [ ] Running `python detect.py --source 0` shows live webcam detection (if GPU available, should see ~30 FPS; CPU ~1–2 FPS)

---

**Last Updated**: December 2025  
**Project Type**: YOLOv5 Multi-Model Anomaly Detection  
**Key Dependencies**: PyTorch, OpenCV, Flask, YOLOv5 utils  
**Primary Entrypoint**: `app.py` (web UI) or `detect.py` (CLI)
