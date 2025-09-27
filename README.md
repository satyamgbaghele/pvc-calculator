PVC Production Calculator (Web)

This project is a web conversion of a Tkinter-based PVC production calculator.

What I changed
- Rewrote the calculation logic as a Flask web app in `clculationsheet.py`.
- Added a responsive HTML/CSS frontend in `templates/index.html` and `static/styles.css`.
- Added `requirements.txt` with Flask and MarkupSafe.

How to run (Windows, cmd.exe)

1. Create and activate a virtual environment (recommended):

```cmd
python -m venv .venv
.\.venv\Scripts\activate
```

2. Install dependencies:

```cmd
pip install -r requirements.txt
```

3. Run the app:

```cmd
python clculationsheet.py
```

4. Open your browser to http://127.0.0.1:5000

Notes
- The app uses the same formulas as the original script. Default inputs are provided for convenience.
- If you want a standalone executable later, I can add packaging instructions (PyInstaller).
 - The UI now runs as a single-page app (SPA) with live client-side calculations. If JavaScript is disabled, the server-side form still works as a fallback.
 - The UI now runs as a single-page app (SPA) with live client-side calculations. If JavaScript is disabled, the server-side form still works as a fallback.

Vercel (static deployment) instructions
--------------------------------------
If you want to deploy the client-side SPA only (no Flask backend) to Vercel, follow these steps. This publishes the static `public/` folder which uses the existing `static/` CSS and JS.

1. Ensure the repo contains `public/index.html`, the `static/` folder, and `vercel.json` (already added).

2. Sign in to Vercel (https://vercel.com) and click "New Project" -> "Import Git Repository" -> choose your GitHub repo.

3. Vercel should auto-detect a static project. If it asks for build settings, set them to default (no build command). The `vercel.json` already indicates the `public/` folder as the source.

4. Click Deploy. Your site will be available at a vercel.app domain with HTTPS.

Notes:
- This deploys only the static frontend; any server-side logic in Flask will not run on Vercel. The SPA performs all calculations in the browser.
- For deploying the full Flask app (server-side) use a different host (Render, Railway, PythonAnywhere) or create a separate API service.
