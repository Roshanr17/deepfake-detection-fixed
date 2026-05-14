# Deepfake Detection Web App Deployment

This package contains the fixed Flask web application for deepfake video detection.

## Files Included:
- `app.py` - Main Flask application with improved error handling
- `Procfile` - Render deployment configuration
- `requirements.txt` - Python dependencies
- `runtime.txt` - Python version specification
- `models/` - Trained model files
- `templates/` - HTML templates
- `static/` - Static assets
- `train_deepfake_detector.py` - Model training code
- `predict_deepfake.py` - Prediction utilities

## Deployment Instructions:

### Option 1: GitHub + Render (Recommended)
1. Create a new GitHub repository
2. Upload all files from this package to the repository
3. Connect the repository to Render:
   - Go to https://render.com
   - Create new Web Service
   - Connect your GitHub repo
   - Set build command: `pip install -r requirements.txt`
   - Set start command: `gunicorn app:app --bind 0.0.0.0:$PORT --timeout 120`

### Option 2: Manual Upload
1. Create a new Render Web Service
2. Choose "Static Site" or "Web Service"
3. Upload the `deployment.zip` file
4. Configure the same build/start commands as above

## Testing
The app has been tested locally and works correctly:
- GET requests return the upload form
- POST requests with video files return predictions
- Error handling prevents crashes

## Key Fixes Applied:
- Better file upload error handling
- Fallback upload directory creation
- Increased Gunicorn timeout (120s)
- Proper exception logging
- Graceful error responses