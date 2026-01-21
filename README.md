# Trilium Notes - MySandbox Fork

This is a fork of [TriliumNext/Notes](https://github.com/TriliumNext/Notes) with auto-login functionality for iframe embedding in [MySandbox](https://my-sandbox.io).

## What's Modified

The `login.ejs` template has been modified to automatically log in with demo credentials when the application is loaded inside an iframe. This enables seamless demo experiences without requiring users to manually enter credentials.

### Auto-login Behavior

When Trilium detects it's running inside an iframe:
1. Sets the password field to `Demo123!`
2. Automatically submits the login form
3. Uses `sessionStorage` to prevent login loops

### Files Changed

- `apps/server/src/assets/views/login.ejs` - Added auto-login script

## Demo Credentials

- **Password**: `Demo123!`

Note: Trilium uses a single password authentication (no username/email).

## Usage

### Docker

```bash
docker pull ghcr.io/gregbaron/trilium-mysandbox:latest

docker run -d \
  --name trilium \
  -p 8080:8080 \
  -v trilium-data:/home/node/trilium-data \
  ghcr.io/gregbaron/trilium-mysandbox:latest
```

### Environment Variables

For iframe embedding without authentication, you can also use:
```bash
TRILIUM_GENERAL_NOAUTHENTICATION=true
```

## Original Project

This fork is based on [TriliumNext/Notes](https://github.com/TriliumNext/Notes), a hierarchical note-taking application.

## License

Same license as the original project - AGPL-3.0.
