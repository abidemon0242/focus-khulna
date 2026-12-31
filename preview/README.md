# Web Preview

A static Test Lab dashboard is served from `preview/index.html`.

## Deployment

The workflow at `.github/workflows/pages-preview.yml` publishes the `preview/` directory to GitHub Pages whenever preview files change on `main`, and supports manual runs.

Repository setup is still required once: open Settings → Pages → Build and deployment → Source, then select **GitHub Actions**.

After the first successful workflow run, GitHub Pages displays the published site URL in Settings → Pages and in the deployment job.

## Scope

The dashboard tracks research status and a browser-local test checklist. It does not execute or emulate the Android application. APK behaviour must be validated on Android.
