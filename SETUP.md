# Forgejo Setup with Cloudflare Tunnel

Self-hosted Forgejo at `https://git.innoscout.pro/` with SSH on port 2222.

## Prerequisites

- Docker and Docker Compose
- A Cloudflare account with `innoscout.pro` domain

## 1. Create Cloudflare Tunnel

1. Go to **Cloudflare Zero Trust** > **Networks** > **Tunnels**
2. Create a tunnel, name it (e.g. `forgejo`)
3. Copy the tunnel token
4. Add a **Public Hostname** rule:
   - Subdomain: `git`
   - Domain: `innoscout.pro`
   - Service type: `HTTP`
   - URL: `forgejo:3000`

## 2. Configure and Start

```bash
# Create .env with your tunnel token
echo "CLOUDFLARE_TUNNEL_TOKEN=your-token-here" > .env

# Start services
docker compose up -d
```

## 3. Verify

- Web: `https://git.innoscout.pro/` should show the Forgejo setup page
- SSH: `ssh -p 2222 git@<server-ip>` should respond

## 4. Git clone via SSH

```bash
git clone ssh://git@git.innoscout.pro:2222/dmitry/palimpsest.git
```

Note: Cloudflare Tunnel only proxies HTTP/HTTPS. SSH access (port 2222) goes
directly to the server IP. If you need SSH through Cloudflare, configure
`cloudflared access` on the client side.

## Troubleshooting

**Error 1033 (Tunnel disconnected):**
- Check `docker logs cloudflared` — the token may be expired
- Regenerate the token in Cloudflare dashboard and update `.env`
- `docker compose restart cloudflared`

**Forgejo shows wrong URL in clone buttons:**
- Verify `FORGEJO__server__ROOT_URL` is `https://git.innoscout.pro/`
- Restart: `docker compose restart forgejo`
