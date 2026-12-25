# DKS App Publisher

This repository publishes Android APK releases to the [DKS Apps website](https://dev-project-liftoff.lovable.app). It contains only the release-publishing workflow and its setup instructions.

## INSTRUCTIONS

**Create and publish a GitHub Release first, with the APK attached.** Then run the **Publish to DKS Apps** workflow.

A tag alone or a draft release is not sufficient. The manual workflow cannot find the APK until the release has been published and the release asset is attached.

## Publishing

The publisher workflow is reusable. App repositories publish their own release assets and define their app ID, display name, and optional description in their caller workflow. This keeps app metadata and releases with the app source.

Add `.github/workflows/publish.yml` to an app repository:

```yaml
name: Publish to DKS Apps

on:
  release:
    types: [published]

permissions:
  id-token: write
  contents: read

jobs:
  publish:
    uses: a28460986-creator/dks-app-publisher/.github/workflows/publish.yml@main
    with:
      app_id: app.example
      app_name: Example App
      description: Short description of the app
```

The caller may include `release_tag` only when needed for a manual call. Published release events use the release tag automatically.

The release must contain exactly one APK asset. The first asset whose name contains `icon` or `logo` and ends in `.png`, `.webp`, `.jpg`, `.jpeg`, or `.svg` is used as the optional icon. If more than one `.apk` asset is attached, publishing fails.

The workflow validates the app ID, name, description, and version, downloads the assets from the calling repository, uploads the APK, uploads an icon if present, then publishes or updates the listing. Reusing the same app ID updates the existing entry.

OIDC credentials are requested fresh for each store API call. No upload key or other secret is used.

## Manual publishing

Use **Actions > Publish to DKS Apps > Run workflow** in this repository to publish an existing release held here. Enter the required app ID, app name, and release tag, plus an optional description.

The release tag, with a leading `v` removed, is used as the app version.

## Removing an app

Use **Actions > Remove from DKS Apps > Run workflow** in this repository. Enter the app ID and type the same ID again in `confirm`.

Removal is manual. A GitHub Release or tag deletion does not remove an app from the store.

**Removal permanently deletes the app listing and every stored file for that app ID.** It cannot be undone.
