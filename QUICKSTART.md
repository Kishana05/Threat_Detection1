# Quick Start Guide — Video Anomaly Detection

## ✅ Setup Complete!

Your Flask web app is now running at: **http://127.0.0.1:5000**

---

## 🚀 Quick Test (5 minutes)

### Step 1: Create a Test Account
1. Open http://127.0.0.1:5000 in your browser
2. Click **"Register"** button
3. Fill in the form:
   - **Name**: `testuser`
   - **Password**: `test123`
   - **Mobile**: `1234567890`
   - **Email**: `test@example.com`
4. Click **"Register"** button
5. You should see: ✅ `Successfully Registered`

### Step 2: Login
1. Enter your credentials:
   - **Name**: `testuser`
   - **Password**: `test123`
2. Click **"Login"** button
3. You should see the detection dashboard with 8 anomaly detection buttons

### Step 3: Add Test Images/Videos (Optional)
To test the detectors, add sample files to the static folders:

```powershell
# Create test directories (if they don't exist)
New-Item -ItemType Directory -Force -Path .\static\testvandalism
New-Item -ItemType Directory -Force -Path .\static\testcrowd_pushing
New-Item -ItemType Directory -Force -Path .\static\testfight
New-Item -ItemType Directory -Force -Path .\static\testfire
New-Item -ItemType Directory -Force -Path .\static\testaccident
New-Item -ItemType Directory -Force -Path .\static\testweapon
New-Item -ItemType Directory -Force -Path .\static\testshop
New-Item -ItemType Directory -Force -Path .\static\testlarge_crowd

# Copy test images/videos into these folders
# Example: Copy-Item C:\my_videos\crowd.mp4 .\static\testcrowd_pushing\
```

Once test files are added, the dropdowns will populate and you can run detections.

### Step 4: Run a Detection
1. Select a detection type (e.g., "Vandalism Detection")
2. If test files exist, select one from the dropdown
3. Click the detection button
4. The app will:
   - Write the file path to `temp.txt`
   - Run the corresponding detection script (e.g., `vandalism.py`)
   - Display results in the browser (usually takes 5-30 seconds depending on file size and GPU availability)

---

## 📊 Available Detection Models

| Button | Script | Model | Detects |
|--------|--------|-------|---------|
| Vandalism | `vandalism.py` | `Vandalism.pt` | Vandalism |
| Crowd Pushing | `crowd_pushing.py` | `crowd_pushing.pt` | Crowd pushing incidents |
| Fighting | `fighting.py` | `fighting.pt` | Physical altercations |
| Fire Detection | `fire_detection.py` | `fire_smoke.pt` | Fire/smoke |
| Accident | `Accidents_detection.py` | `Accident.pt` | Traffic accidents |
| Weapon | `weapon_detection.py` | `weapon.pt` | Weapons |
| Shop Lifting | `Shop_lifting.py` | `shoplifting.pt` | Shoplifting |
| Large Crowd | `large_crowd.py` | `large_crowd.pt` | Large crowds |

---

## ⚙️ Command-Line Alternatives (Advanced)

If you prefer not to use the web UI, run detections directly:

### Generic Detection
```powershell
# Activate venv first
.\.venv\Scripts\Activate.ps1

# Run detection on an image
python detect.py --weights crowd_pushing.pt --source path/to/image.jpg --imgsz 640

# Or on a video
python detect.py --weights fighting.pt --source path/to/video.mp4

# Or on webcam (0 = default camera)
python detect.py --weights crowd_pushing.pt --source 0
```

### Specific Task Script
```powershell
# Write file path to temp.txt
Set-Content -Path temp.txt -Value "path/to/video.mp4"

# Run the script
python vandalism.py
```

### Results
Output files are saved to: `runs/detect/exp/` (or `exp0`, `exp1`, etc.)
- Annotated video/image with bounding boxes
- Text files with detection coordinates (if `--save-txt` is enabled)

---

## 🐛 Troubleshooting

### Registration Returns Error / Page Refreshes
- **Cause**: SQL injection vulnerability in original code (uses string concatenation)
- **Status**: ⚠️ Known issue; not fixed in v1 to preserve original behavior
- **Workaround**: Use simple alphanumeric usernames/passwords (avoid special characters like `'`, `"`)

### No Test Images Appear in Dropdown
- **Cause**: `static/testX/` directories don't have any image/video files
- **Fix**: Add `.jpg`, `.png`, or `.mp4` files to the corresponding `static/test*/` folder

### Detection Runs But Shows No Results
- **Cause**: Model weights file missing or incorrect path
- **Fix**: Ensure `.pt` files exist at repo root (e.g., `crowd_pushing.pt`, `vandalism.pt`)
- Check terminal output for: `FileNotFoundError` or model loading errors

### Detection Takes a Long Time
- **Cause**: CPU-only mode (no GPU detected)
- **Fix**: 
  - Check if GPU available: `python -c "import torch; print(torch.cuda.is_available())"`
  - If `False`, install CUDA-enabled PyTorch from https://pytorch.org
  - GPU: ~5-30 seconds per video; CPU: ~30-120 seconds (or more)

### Flask App Crashes After Clicking Detection
- **Cause**: Script error in `vandalism.py`, `fighting.py`, etc.
- **Fix**: Check Flask terminal output for Python errors; may need to remove external integrations (Telegram bot, serial hardware)

---

## 📝 Important Notes

### Database
- User credentials stored in **`user_data.db`** (SQLite)
- Each registration creates a new record
- Credentials are stored in **plain text** (⚠️ not secure—for demo only!)

### Temp File
- **`temp.txt`** is used to pass the selected file path from web UI to detection script
- Do not manually edit during active detection

### External Integrations (Optional)
Some scripts integrate with external services:
- **Telegram bot** (`vandalism.py`): Sends alerts on detection (requires valid bot token)
- **Serial hardware** (`serial_test.Send()`): Communicates with devices like Arduino (requires hardware)
- Both gracefully fail if not configured; safe to ignore

### Performance Tips
- Use **GPU** if available (10-50x faster than CPU)
- Reduce **`--imgsz`** (e.g., 320 instead of 640) for faster inference on large videos
- Use **smaller models** if available (e.g., YOLOv5n instead of YOLOv5l)

---

## 🔗 Useful Links

- **Comprehensive Guide**: `.github/copilot-instructions.md`
- **Original Setup Notes**: `SETUP_COMPLETE.md`
- **Flask Docs**: https://flask.palletsprojects.com
- **YOLOv5 Docs**: https://github.com/ultralytics/yolov5
- **PyTorch**: https://pytorch.org

---

## Stop the App

Press **`Ctrl+C`** in the terminal where Flask is running, or:
```powershell
taskkill /F /IM python.exe
```

---

**Happy detecting! 🎯**
