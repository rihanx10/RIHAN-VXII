# RIHAN Render Deployment

## Deploy
1. Upload the contents of this folder to the root of a GitHub repository (not the enclosing folder).
2. In Render, choose **New + → Blueprint** and connect that repository.
3. Render detects `render.yaml`. Set `ADMIN_PASSWORD` when prompted. Use a strong private password.
4. Create the service and wait for the build to finish. Open the `onrender.com` URL.

## Runtime
- Build: `pip install --upgrade pip && pip install -r requirements.txt`
- Start: `python app.py`
- The app binds to `0.0.0.0` and reads Render's `PORT` environment variable.

## Important free-plan limitation
Render Free web services can sleep when idle and their local filesystem is ephemeral. JSON data, account/session state and generated team files may be lost after a restart or redeploy. A persistent disk is not available on the free web plan. This package does not add a database or change the application's core behavior.

## Admin
The admin panel authenticates with the `ADMIN_PASSWORD` environment variable. Set it privately in Render; do not commit it to GitHub.
