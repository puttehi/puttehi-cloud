# puttehi-cloud

Personal server.

## Quick start

1. Clone the repo
2. Add the secrets below
3. Create the server: `terraform apply` in `linode/infra`, with `../secrets/SECRET` sourced
4. Set it up: `make play-vps` in `linode/ansible`
5. Deploy the apps: `make play-deploy-stack`, with `PODMAN_USER` and `PODMAN_PASSWORD` set for ghcr.io

| Secret | Location |
|---|---|
| Linode token | `linode/secrets/SECRET`, see `linode/infra/README.md` |
| Longview API key | `linode/secrets/longview.key` |
| Root SSH key | `linode/secrets/linode-vps-root.pub`, `~/.ssh/linode-vps-root` |
| puttehi login key | `~/.ssh/linode-vps-puttehi.pub` |
| GitHub keys for the server | `~/.ssh/github-debi*` |
| Vouch GitHub OAuth app | `~/.ssh/vps/github_client_id`, `~/.ssh/vps/github_client_secret` |

## GitHub / CI

On push to `main`, `deploy-stack.yml` deploys the apps. Repo secrets: `SSH_KEY` (root SSH key), `VOUCH_CLIENT_ID` and `VOUCH_CLIENT_SECRET`.
