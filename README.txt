# Pneuma SGU — flat Android project

All project files are in the repository root. The only required folder is
`.github/workflows`, because GitHub Actions only discovers workflows there.

## Upload
Upload the contents of this ZIP to the root of your GitHub repository,
preserving `.github/workflows/main.yml`.

## Build
Open Actions → Build Android APK → Run workflow.
When complete, open the workflow run and download the `Pneuma-SGU-APK` artifact.

The APK is built as a WebView wrapper around `index.html`.
