# Prediction API task

Implement POST /predict in FastAPI. Accept multipart image and feedType (maize_silage, green_fodder or dry_hay). Validate actual content and size. Allow the frontend development origin http://127.0.0.1:5173 in CORS. Return JSON with status and recommendation strings, optional feedType, modelScore from 0 to 1 and visibleIndicators array of strings.

Example integration fixture

    {"status":"Test response","recommendation":"Connection verified. No AI inference performed.","visibleIndicators":[]}

Document installation and startup commands here. Do not silently return fixtures for real predictions.
