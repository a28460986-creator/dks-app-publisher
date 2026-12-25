# DKS App Publisher

This repository publishes Android APK releases to the [DKS Apps website](https://dev-project-liftoff.lovable.app). It contains only the release-publishing workflow and its setup instructions.

## Setup

1. In `.github/workflows/publish.yml`, set `STORE`, `APP_ID`, and `APP_NAME` for the app.
2. Create and publish a GitHub Release with an `.apk` file attached.

When a release is published, the workflow obtains a short-lived OIDC token, uploads the APK, and publishes the app entry. Reusing the same `APP_ID` updates that entry in place. The release tag is used as the app version.
