# DKS App Publisher

This repository publishes Android APK releases to the [DKS Apps website](https://dev-project-liftoff.lovable.app). It contains only the release-publishing workflow and its setup instructions.

## Setup

1. In `.github/workflows/publish.yml`, set `STORE`, `APP_ID`, and `APP_NAME` for the app.
2. Create and publish a GitHub Release with an `.apk` file attached. Add an icon or logo image asset to include an app icon on the website. To retry publishing an existing release, use **Actions > Publish to DKS Apps > Run workflow** and enter its release tag.

When a release is published, the workflow obtains a short-lived OIDC token, uploads the APK, and publishes the app entry. It can also be run manually to publish an existing release. Reusing the same `APP_ID` updates that entry in place. The release tag, without a leading `v`, is used as the app version.
