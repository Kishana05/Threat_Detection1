# Setup Complete ✅

## What Was Done
1. ✅ Created virtual environment (`.venv`)
2. ✅ Installed all 50+ dependencies from `requirements.txt`
3. ✅ Started Flask web app on `http://127.0.0.1:5000`

## Flask App is Running
The video anomaly detection Flask web UI is now live!

**Access it here**: [http://127.0.0.1:5000](http://127.0.0.1:5000)

### What You Can Do in the Web UI
1. **Register/Login**: Create an account with username & password
2. **Select Detection Task**: Choose from 8 anomaly types:
   - Vandalism detection
   - Crowd pushing detection
   - Fighting detection
   - Fire detection
   - Accident detection
   - Weapon detection
   - Shoplifting detection
   - Large crowd detection
3. **Upload Test Image/Video**: Select from dropdown (requires files in `static/testX/` folders)
4. **View Results**: See annotated detections with confidence scores

## Next Steps

### Option 1: Test via Web UI (Easiest)
1. Open http://127.0.0.1:5000 in your browser
2. Register a new account
3. Select a test image/video from the dropdown
4. Click a detection button (e.g., "Vandalism Detection")
5. View the annotated results

**Note**: To see results, you need to add test images/videos to the `static/` folders:
```
static/
  ├── testvandalism/        (add .jpg, .png, or .mp4 files here)
  ├── testcrowd_pushing/
  ├── testfight/
  ├── testfire/
  ├── testaccident/
  ├── testweapon/
  ├── testshop/
  └── testlarge_crowd/
```

### Option 2: Run Detection CLI Directly
In a new PowerShell terminal (keep Flask running):
```powershell
cd D:\downloads\VIDEO_ANOMALY_DETECTION_HW\VIDEO_ANOMALY_DETECTION

# Activate venv
.\.venv\Scripts\Activate.ps1

# Test detection on an image
python detect.py --weights crowd_pushing.pt --source path/to/test_image.jpg --imgsz 640

# Or test on webcam (0 = default camera)
python detect.py --weights crowd_pushing.pt --source 0

# Results will be saved to runs/detect/exp/
```

### Option 3: Run Specific Task Script
```powershell
# Write a test file path to temp.txt
Set-Content -Path temp.txt -Value "static/testvandalism/test.jpg"

# Run the vandalism detector
python vandalism.py
```

## Troubleshooting

### Flask App Won't Start?
- Verify venv is active: should see `(.venv)` at terminal prompt
- Check if port 5000 is already in use:
  ```powershell
  netstat -ano | findstr :5000
  ```
- Try a different port:
  ```powershell
  python app.py  # Then modify app.run() in app.py to port 5001
  ```

### No Test Images Available?
- Add sample images/videos to the `static/testX/` directories
- Example: `static/testvandalism/video1.mp4`
- Can use any `.jpg`, `.png`, or `.mp4` file

### GPU Not Being Used?
Check if CUDA is available:
```powershell
python -c "import torch; print(torch.cuda.is_available())"
```
If `False`, you're using CPU (slower). To install GPU support:
- Go to https://pytorch.org/get-started/locally
- Find your CUDA version (`nvidia-smi`)
- Copy the `pip install` command for CUDA + PyTorch
- Run it to replace torch with GPU version

### Still Having Issues?
Refer to the comprehensive guide: `.github/copilot-instructions.md`

---

## Commands to Remember

**Activate venv (each new terminal)**:
```powershell
.\.venv\Scripts\Activate.ps1
```

**Run Flask web app**:
```powershell
python app.py  # Runs on http://127.0.0.1:5000
```

**Run detection directly**:
```powershell
python detect.py --weights MODEL.pt --source INPUT.jpg
```

**Stop Flask app**: Press `Ctrl+C` in the terminal

---

**Happy detecting! 🚀**
