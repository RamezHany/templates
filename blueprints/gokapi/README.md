# Gokapi

Runs [Gokapi](https://github.com/Forceu/Gokapi) — a lightweight self-hosted file sharing server. The template deploys the official image (`f0rc3/gokapi:v2.2.4`) with SQLite data and config on persistent volumes.

## First run

1. Open the domain. Gokapi redirects to `/setup` until the wizard is finished.
2. Keep SQLite. In Docker, bind-to-localhost is disabled automatically. Set the public URL to the assigned domain.
3. Choose username/password authentication and create the admin account. Those credentials are created by you; the template does not generate a default password.
4. After setup, sign in at `/admin` with that account.

## Secrets and data

Uploads live in `gokapi-data`. Configuration, including the admin account, lives in `gokapi-config`. Both volumes survive redeploys.
