# Webapp Development & Deployment Flow

End-to-end flow for building Next.js apps with Claude Code on a Mac and deploying them to a Raspberry Pi behind Traefik.

## Architecture

```
┌──────────────┐         ┌─────────┐         ┌──────────────────┐
│     Mac      │  push   │ GitHub  │  pull   │ pilab (Pi 5)     │
│  ~/dev/      │────────▶│  repo   │────────▶│ Docker container │
│  webapps/    │         │         │         │ port 3001..N     │
└──────────────┘         └─────────┘         └────────┬─────────┘
                                                      │ HTTP
                                                      │ LAN
                                                      ▼
                              ┌────────────────────────────────┐
                              │ harp (Pi)                      │
                              │ Traefik (file provider, certs) │
                              │ <app>.verluc.net  ──────────▶  │
                              └────────────────────────────────┘
                                            ▲
                                            │ HTTPS via Cloudflare
                                       (verluc.net)
```

## What's in this bundle

| Path | Purpose |
|------|---------|
| `scripts/mac/new-webapp.sh` | Bootstrap a new app on the Mac (folder, Next.js, git, GitHub repo, CLAUDE.md) |
| `scripts/mac/dev.sh` | Start local dev server |
| `scripts/pilab/deploy.sh` | Pull from GitHub & redeploy a single app on pilab |
| `scripts/pilab/setup-pilab.sh` | One-time pilab bootstrap (Docker network, dirs, port registry) |
| `scripts/harp/add-app-route.sh` | Generate a Traefik file-provider config for a new app |
| `templates/nextjs-app/` | Files copied into every new app (Dockerfile, compose, CLAUDE.md, etc.) |
| `docs/SETUP.md` | One-time setup checklist |
| `docs/WORKFLOW.md` | Daily workflow: create → develop → test → deploy → iterate |
| `docs/TROUBLESHOOTING.md` | Common issues |

## Quick start (after one-time setup)

```bash
# On Mac — create a new app
~/dev/webapps/scripts/new-webapp.sh my-app

# Develop with Claude Code
cd ~/dev/webapps/my-app
claude
# ...iterate, test locally with: npm run dev

# Push changes
git add . && git commit -m "feat: initial" && git push

# Deploy on pilab (one command from your Mac)
ssh pilab "~/webapps/scripts/deploy.sh my-app"

# First-time only: register the route on harp
ssh harp "~/traefik/scripts/add-app-route.sh my-app 192.168.1.<pilab-ip>:3001"
```

See `docs/SETUP.md` for the one-time setup, then `docs/WORKFLOW.md` for the steady-state flow.
