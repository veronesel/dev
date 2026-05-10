# TROUBLESHOOTING.md

## Build errors

### `better-sqlite3` fails to compile on pilab
The Dockerfile already installs `python3 make g++ libc6-compat` in the deps stage. If you removed those, restore them. The error usually mentions `node-gyp` or `python`.

### "out of memory" during `npm run build` on pilab
Pi 5 with 8GB usually handles Next.js builds, but very large apps may swap. Mitigations:
1. Add swap on pilab: `sudo fallocate -l 4G /swapfile && sudo chmod 600 /swapfile && sudo mkswap /swapfile && sudo swapon /swapfile`
2. Set `NODE_OPTIONS=--max-old-space-size=4096` in the Dockerfile builder stage.

### Build is too slow
First builds take 3–5 minutes on Pi 5. Subsequent builds with no dep changes should be ~30 seconds thanks to BuildKit cache mounts. If they aren't:
- Confirm BuildKit is enabled: `export DOCKER_BUILDKIT=1` (it's the default on recent Docker).
- Confirm `package-lock.json` is committed; otherwise `npm ci` fails and the cache is useless.

---

## Runtime errors

### Container starts then crashes
```bash
ssh pilab "cd ~/webapps/<app> && docker compose logs --tail=200"
```
Common causes:
- `.env` missing required vars (check `.env.example`)
- SQLite path not writable — confirm volume mount and that `/app/data` is owned by the `nextjs` user (the Dockerfile handles this; don't override).

### Health check fails
- The `app/api/health/route.ts` file must exist and return 200.
- The container listens on port 3000 internally; the host port is whatever the registry assigned. Don't confuse them.

### "address already in use" on pilab
Port collision. Inspect:
```bash
ssh pilab "ss -tlnp | grep <port>"
ssh pilab "cat ~/webapps/.ports.env"
```
Edit `.ports.env` to fix the allocation, then redeploy.

---

## Traefik / TLS errors

### 502 Bad Gateway from Traefik
- Traefik can't reach pilab. From harp, test:
  ```bash
  ssh harp "curl -I http://192.168.1.<pilab-ip>:<port>/api/health"
  ```
- If unreachable, check pilab firewall (`sudo ufw status`) and that the container is actually listening on 0.0.0.0, not 127.0.0.1.

### TLS cert not issued
- Traefik logs on harp will show ACME errors.
- Confirm your existing `certResolver` name matches `CERT_RESOLVER` env in `add-app-route.sh`. If you named it `letsencrypt` instead of `cloudflare`, run:
  ```bash
  CERT_RESOLVER=letsencrypt ~/traefik/scripts/add-app-route.sh <app> <ip>:<port>
  ```

### Cloudflare CNAME not resolving
- DNS propagation can take a few minutes.
- If using Cloudflare proxy (orange cloud) ensure your Traefik handles the proxied IPs correctly. Most setups use Cloudflare in DNS-only mode (grey cloud) when Traefik is the TLS terminator.

---

## Git / deploy errors

### `git pull` fails with "Permission denied (publickey)"
SSH key on pilab not registered with GitHub. See `SETUP.md` § 2.3.

### Deploy script aborts with "GH_USER not set"
```bash
ssh pilab "echo 'export GH_USER=<your-github-username>' >> ~/.bashrc"
```

### Wrong branch deployed
The deploy script uses `git pull --ff-only` on whatever branch is checked out. To switch:
```bash
ssh pilab "cd ~/webapps/<app> && git checkout <branch> && ~/webapps/scripts/deploy.sh <app>"
```

---

## Sanity checks

```bash
# Are all my apps healthy?
ssh pilab "docker ps --format 'table {{.Names}}\t{{.Status}}'"

# What's Traefik routing right now?
ssh harp "ls ~/traefik/dynamic/"

# Disk space on pilab?
ssh pilab "df -h /"
ssh pilab "docker system df"

# Clean up old images
ssh pilab "docker system prune -af --filter 'until=168h'"   # >7 days old
```
