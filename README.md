# DKS App Publisher

This repository publishes Android APK releases to the [DKS Apps website](https://dev-project-liftoff.lovable.app). It contains only the release-publishing workflow and its setup instructions.

## Setup

1. Add a repository Actions secret named `APP_UPLOAD_KEY` with the upload key from the DKS Apps site (**Settings → Secrets and variables → Actions**).
2. In `.github/workflows/publish.yml`, set `APP_ID` to the app's stable ID and `APP_NAME` to its display name.
3. Create and publish a GitHub Release with an `.apk` file attached.

When a release is published, the workflow uploads its APK and publishes the app entry. Reusing the same `APP_ID` updates that entry. The release tag is used as the app version. Attach one APK per release.

The workflow uses the GitHub-provided token with read-only repository contents permission; the upload key is used only to authenticate to the DKS Apps site.
