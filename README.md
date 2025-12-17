# Development Patches for Immich

This repository contains git patches for development workflows when contributing
to [immich-app/immich](https://github.com/immich-app/immich).

## Use Case

These patches are useful for:

- Applying temporary fixes during local development
- Testing changes before creating pull requests
- Sharing development modifications with other contributors

## Applying Patches

To apply a patch to your local Immich repository:

```bash
cd /path/to/immich-app/immich
git apply <file>.patch
```

## Creating Patches

To create a patch from your changes:

```bash
git format-patch -1 <commit-hash>
```

## Available Patches

### [0001-mobile-setup.patch](https://github.com/timonrieger/immich-patches/blob/main/patches/0001-mobile-setup.patch)

Fixes an issue where the `swift-structured-queries` package (a dependency of
`sqlite-data`) uses Swift macros that must be enabled in the Xcode project build
settings, but they aren't currently enabled.

### [0002-devcointainer-setup.patch](https://github.com/timonrieger/immich-patches/blob/main/patches/0002-devcointainer-setup.patch)

Fixes errors about missing `UPLOAD_LOCATION` environment variable in the
devcontainer setup.

### [0003-macos-docker-permission.patch](https://github.com/timonrieger/immich-patches/blob/main/patches/0003-macos-docker-permission.patch)

Fixes permission denied errors when using Colima or Docker Desktop on macOS by changing the postgres data directory from a bind mount (`./postgres`) to a Docker volume (`pgdata`). This resolves the "chown: changing ownership of '/var/lib/postgresql/data': Permission denied" error that causes the postgres
container to crash repeatedly.
