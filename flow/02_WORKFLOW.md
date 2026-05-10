# WORKFLOW.md — Daily flow

Two paths: **new app** vs **iterating on an existing app**.

---

## A. Create a new app (≈ 3 minutes)

```bash
# 1. Bootstrap (creates folder, Next.js, GitHub repo, initial push)
new-webapp.sh my-app

# 2. Develop with Claude Code
cd ~/dev/webapps/my-app
claude
# ...prompt Claude to build features. CLAUDE.md gives it project context.

# 3. Test locally
npm run dev          # http://localhost:3000

# 4. Commit & push (Claude Code can do this for you, or:)
git add . && git commit -m "feat: my first feature" && git push

# 5. First-time deploy on pilab
ssh pilab "~/webapps/scripts/deploy.sh my-app --first-time"
# Output: "Allocated port 3001. Edit .env, then re-run."

ssh pilab "nano ~/webapps/my-app/.env"     # set NEXTAUTH_SECRET etc.
ssh pilab "~/webapps/scripts/deploy.sh my-app"

# 6. Register Traefik route (one-time per app)
ssh harp "~/traefik/scripts/add-app-route.sh my-app 192.168.1.<pilab-ip>:3001"

# 7. Add Cloudflare CNAME: my-app.verluc.net → <your harp record>

# Live at https://my-app.verluc.net 🎉
```

---

## B. Iterate on an existing app (≈ 30 seconds + build time)

```bash
# 1. Edit with Claude Code on Mac
cd ~/dev/webapps/my-app
claude
# ...iterate

# 2. Test locally
npm run dev

# 3. Push
git add . && git commit -m "feat: foo" && git push

# 4. Deploy
ssh pilab "~/webapps/scripts/deploy.sh my-app"
```

That's the entire steady-state loop.

---

## Useful one-liners

```bash
# Tail logs
ssh pilab "~/webapps/scripts/deploy.sh my-app --logs"

# Container status
ssh pilab "~/webapps/scripts/deploy.sh my-app --status"

# Rollback to previous commit
ssh pilab "~/webapps/scripts/deploy.sh my-app --rollback"

# List all deployed apps and their ports
ssh pilab "cat ~/webapps/.ports.env"

# See deploy history
ssh pilab "tail -50 ~/webapps/.deployed.log"

# Update an env var without redeploying code
ssh pilab "nano ~/webapps/my-app/.env && cd ~/webapps/my-app && docker compose up -d"

# Force full rebuild (no cache) — useful if Dockerfile/deps look stale
ssh pilab "cd ~/webapps/my-app && docker compose build --no-cache && docker compose up -d"
```

---

## Suggested aliases for your Mac `~/.zshrc`

```zsh
alias wapp='cd ~/dev/webapps'
deploy() {
  local app="${1:?app name required}"
  ssh pilab "~/webapps/scripts/deploy.sh $app"
}
applogs() {
  local app="${1:?app name required}"
  ssh pilab "~/webapps/scripts/deploy.sh $app --logs"
}
```

Then your daily flow becomes:
```bash
git push && deploy my-app
```
