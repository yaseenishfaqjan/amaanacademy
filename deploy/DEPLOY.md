# Amaan Academy — VPS deploy (static site, follows the Scalaro playbook)

VPS: `root@209.145.55.76` · key `~/.ssh/orion_vps` · shared nginx at `/opt/scalaro/`

This is a **static site**, so the container is just nginx serving the files. The shared
Scalaro nginx reverse-proxies `amaanacademy.com` → `amaanacademy-app:80`.

## First-time setup

```bash
# 1. SSH in
ssh -i ~/.ssh/orion_vps root@209.145.55.76

# 2. Get the code (repo already on GitHub)
mkdir -p /opt/amaanacademy && cd /opt/amaanacademy
git clone https://github.com/yaseenishfaqjan/amaanacademy.git .

# 3. Build the image ON the VPS (no Docker Hub needed)
docker build -t amaanacademy:latest .
#    (edit docker-compose.yml image: to  amaanacademy:latest  if building locally)

# 4. Confirm the scalaro network name
docker network ls | grep scalaro     # expect: scalaro-net

# 5. Start the container
docker compose up -d
docker compose ps

# 6. TEST the container before touching DNS/nginx:
docker run --rm --network scalaro-net curlimages/curl -s -o /dev/null -w "%{http_code}\n" http://amaanacademy-app:80/
#    -> 200 means the site serves correctly inside the network
```

## Go live (cutover from cPanel)

```bash
# 7. Point DNS A records @ and www -> 209.145.55.76, then verify:
nslookup amaanacademy.com     # must return 209.145.55.76

# 8. Issue SSL (webroot; needs DNS already pointing here)
mkdir -p /var/www/certbot
certbot certonly --webroot -w /var/www/certbot \
  -d amaanacademy.com -d www.amaanacademy.com \
  --email yasinishfaq5@gmail.com --agree-tos --non-interactive

# 9. Add deploy/scalaro-amaanacademy.conf into /opt/scalaro/nginx.conf, then:
cd /opt/scalaro && docker compose exec nginx nginx -t
docker compose exec nginx nginx -s reload

# 10. Verify
curl -I https://amaanacademy.com     # HTTP/2 200
```

## Updates (next time)

```bash
ssh -i ~/.ssh/orion_vps root@209.145.55.76 \
  "cd /opt/amaanacademy && git pull origin main \
   && docker build -t yaseenishfaq/amaanacademy:latest . \
   && docker compose up -d --force-recreate"
```

**The command printed here until 27 Nov 2026 could not work, and it failed
silently — twice in a row.** It read `docker build -t amaanacademy:latest`,
but `docker-compose.yml` runs **`yaseenishfaq/amaanacademy:latest`**. Those
are two different images. The build succeeded, printed a fresh sha256, and
produced an image that nothing on the box runs; the container kept serving
the previous one. Nothing reported an error at any point.

Two separate traps, and you have to clear BOTH:

- **The tag.** Build the name `docker-compose.yml` actually references. The
  `# or local image: amaanacademy:latest` comment beside it is what invites
  the wrong one — if you ever switch to the short tag, change the compose
  file in the same commit, never just the build command.
- **`--force-recreate`.** Without it, `docker compose up -d` sees the same
  image *tag* and the same container config and answers
  `Container amaanacademy-app  Running` — leaving the old container in place
  even though the image behind that tag is new. `docker ps` then shows
  `Up 42 minutes`, which is the tell.

**So never report this deploy from its exit code.** Every step above exits 0
on a deploy that changed nothing. Check the content inside the container,
which skips nginx and any CDN:

```bash
ssh -i ~/.ssh/orion_vps root@209.145.55.76 \
  "docker exec amaanacademy-app grep -c '<a string from your change>' \
     /usr/share/nginx/html/<the page>/index.html"
```

then curl the live URL for the same string. If the container has it and the
live URL does not, that is a cache, not a failed build.
