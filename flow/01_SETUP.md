# SETUP.md — One-time setup

Do this **once**, then never again. After this you only run the daily workflow in `WORKFLOW.md`.

---

## 1. On your Mac

### 1.1 Install prerequisites

```bash
# If you don't have Homebrew already
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

brew install node git gh
```

### 1.2 Authenticate GitHub CLI

```bash
gh auth login
# Choose: GitHub.com → SSH → upload your existing SSH key (or generate one)
```

Verify:
```bash
gh auth status
```

### 1.3 Install Claude Code

Follow Anthropic's instructions at https://docs.claude.com (search "Claude Code install"). Your existing setup likely already has this.

### 1.4 Set up the webapps directory and templates

```bash
mkdir -p ~/dev/webapps/.templates
mkdir -p ~/dev/webapps/scripts

# Copy the templates folder from this bundle
cp -R /path/to/this/bundle/templates/nextjs-app ~/dev/webapps/.templates/

# Copy the bootstrap script
cp /path/to/this/bundle/scripts/mac/new-webapp.sh ~/dev/webapps/scripts/
chmod +x ~/dev/webapps/scripts/new-webapp.sh

# Optional: add to PATH for global access
echo 'export PATH="$HOME/dev/webapps/scripts:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

### 1.5 Configure SSH to pilab and harp

In `~/.ssh/config`:

```
Host pilab
  HostName 192.168.1.<pilab-ip>
  User <your-pi-user>
  IdentityFile ~/.ssh/id_ed25519

Host harp
  HostName 192.168.1.<harp-ip>
  User <your-pi-user>
  IdentityFile ~/.ssh/id_ed25519
```

Test:
```bash
ssh-copy-id pilab    # if not already done
ssh-copy-id harp
ssh pilab "echo OK"
ssh harp  "echo OK"
```

---

## 2. On pilab (one-time)

### 2.1 Install Docker (if not already)

You mentioned Docker is installed. Verify:
```bash
docker --version
docker compose version
```

If missing:
```bash
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER
newgrp docker
```

### 2.2 Install git and copy the deploy scripts

```bash
sudo apt update && sudo apt install -y git curl

mkdir -p ~/webapps/scripts
# From your Mac, copy the scripts:
#   scp scripts/pilab/setup-pilab.sh pilab:~/webapps/scripts/
#   scp scripts/pilab/deploy.sh      pilab:~/webapps/scripts/
chmod +x ~/webapps/scripts/*.sh

# Run setup
~/webapps/scripts/setup-pilab.sh
```

### 2.3 Configure GitHub access

Add an SSH key to pilab and register it on GitHub (so private repos can clone):

```bash
ssh-keygen -t ed25519 -C "pilab-deploy"
cat ~/.ssh/id_ed25519.pub
# Copy this output and add it at https://github.com/settings/keys
ssh -T git@github.com    # should say "Hi <username>!"
```

Set your GitHub username persistently:
```bash
echo 'export GH_USER=<your-github-username>' >> ~/.bashrc
source ~/.bashrc
```

---

## 3. On harp (one-time, only if Traefik file provider isn't set up)

You said Traefik already handles certs. **If your Traefik already watches a dynamic config directory, skip to 3.2.**

### 3.1 (Conditional) Enable file provider with watch

In your existing `traefik.yml` static config, ensure this block exists:

```yaml
providers:
  file:
    directory: /etc/traefik/dynamic    # or wherever you mount it
    watch: true
```

If you run Traefik in Docker, mount the host dir into the container:
```yaml
# in your harp's docker-compose.yml for Traefik
volumes:
  - ~/traefik/dynamic:/etc/traefik/dynamic:ro
```

Restart Traefik once.

### 3.2 Install the route generator script

```bash
mkdir -p ~/traefik/scripts ~/traefik/dynamic
# From your Mac:
#   scp scripts/harp/add-app-route.sh harp:~/traefik/scripts/
chmod +x ~/traefik/scripts/add-app-route.sh
```

### 3.3 Verify your Cloudflare cert resolver name

Check your existing `traefik.yml`. Find the `certificatesResolvers` block and note the **resolver name** (likely `cloudflare`). If it's different, set it before running the route script:

```bash
echo 'export CERT_RESOLVER=<your-resolver-name>' >> ~/.bashrc
```

---

## 4. Smoke test

From your Mac:

```bash
# 1. Create a test app
new-webapp.sh smoke-test

# 2. Push automatically happened via gh repo create. Now deploy first time:
ssh pilab "GH_USER=<you> ~/webapps/scripts/deploy.sh smoke-test --first-time"
# It will tell you the allocated port. Note it.

# 3. Edit .env on pilab if needed, then:
ssh pilab "~/webapps/scripts/deploy.sh smoke-test"

# 4. Register Traefik route (use the IP/port from step 2)
ssh harp "~/traefik/scripts/add-app-route.sh smoke-test 192.168.1.<pilab-ip>:<port>"

# 5. Add Cloudflare CNAME: smoke-test.verluc.net → <your harp-pointing record>

# 6. Visit https://smoke-test.verluc.net → should show the Next.js welcome page.
```

If all green, you're done. Move on to `WORKFLOW.md`.
