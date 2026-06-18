# Skill: Cloudflare DNS — Managing A Records via API

## When to use
When managing DNS records for domains delegated to Cloudflare: creating, updating, deleting A records. Automate when deploying new Astro projects, changing server IP, or configuring subdomains.

## User Preferences
> Claude: when working with Cloudflare DNS, **always ask**:
> - Which domain / zone? (need to find the Zone ID)
> - Which server IP address? (default `91.142.84.40` — current server, but confirm every time)
> - Proxy through Cloudflare (orange cloud) or DNS-only (gray)?
> - TTL — automatic or a specific value?
> - Is this a new record or an update to an existing one?
> - Do you need an automation script or a one-time operation?

### Default pattern
- **Server**: `91.142.84.40` (HestiaCP, see deploy.md)
- **Proxy**: enabled (Cloudflare CDN + SSL + DDoS protection)
- **TTL**: Auto (when proxy is enabled)
- **Auth method**: API Token (recommended) or Global API Key

---

## Authorization

### Method 1: API Token (recommended)

Create a token: Cloudflare Dashboard → My Profile → API Tokens → Create Token

Minimum permissions:
- **Zone → DNS → Edit**
- **Zone → Zone → Read**

```bash
export CF_API_TOKEN="your-api-token-here"
```

### Method 2: Global API Key (for scripts)

```bash
export CF_API_KEY="your-global-api-key"
export CF_EMAIL="your-email@example.com"
```

> Global API Key has full access to all resources — use with caution. Prefer API Token.

### Verify authorization

```bash
curl -s -X GET "https://api.cloudflare.com/client/v4/user/tokens/verify" \
  -H "Authorization: Bearer $CF_API_TOKEN" \
  | python3 -m json.tool
```

---

## Finding the Zone ID

Every DNS operation requires a Zone ID. Two ways to get it:

### Method 1: From the Dashboard

Cloudflare Dashboard → select the domain → Overview → on the right "API" → Zone ID

### Method 2: Via the API

```bash
DOMAIN="example.com"

ZONE_ID=$(curl -s -X GET \
  "https://api.cloudflare.com/client/v4/zones?name=$DOMAIN" \
  -H "Authorization: Bearer $CF_API_TOKEN" \
  -H "Content-Type: application/json" \
  | python3 -c "import sys, json; print(json.load(sys.stdin)['result'][0]['id'])")

echo "Zone ID: $ZONE_ID"
```

---

## A Record Operations

### Create an A record

```bash
DOMAIN="example.com"
ZONE_ID="your-zone-id"
SUBDOMAIN="app"           # app.example.com
IP="91.142.84.40"
PROXIED=true              # true = via Cloudflare CDN

curl -s -X POST \
  "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/dns_records" \
  -H "Authorization: Bearer $CF_API_TOKEN" \
  -H "Content-Type: application/json" \
  --data "{
    \"type\": \"A\",
    \"name\": \"$SUBDOMAIN\",
    \"content\": \"$IP\",
    \"ttl\": 1,
    \"proxied\": $PROXIED
  }" | python3 -m json.tool
```

> `ttl: 1` means "Auto" — only available with `proxied: true`. For DNS-only set a specific value: `120`, `300`, `3600`, `86400`.

### Create a root A record (@)

```bash
# example.com → 91.142.84.40
curl -s -X POST \
  "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/dns_records" \
  -H "Authorization: Bearer $CF_API_TOKEN" \
  -H "Content-Type: application/json" \
  --data '{
    "type": "A",
    "name": "@",
    "content": "91.142.84.40",
    "ttl": 1,
    "proxied": true
  }' | python3 -m json.tool
```

### Create a wildcard (*) — all subdomains

```bash
curl -s -X POST \
  "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/dns_records" \
  -H "Authorization: Bearer $CF_API_TOKEN" \
  -H "Content-Type: application/json" \
  --data '{
    "type": "A",
    "name": "*",
    "content": "91.142.84.40",
    "ttl": 1,
    "proxied": true
  }' | python3 -m json.tool
```

> A wildcard does not work with per-subdomain SSL — you need Cloudflare Universal SSL or individual records.

### List A records

```bash
# All A records in the zone
curl -s -X GET \
  "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/dns_records?type=A" \
  -H "Authorization: Bearer $CF_API_TOKEN" \
  -H "Content-Type: application/json" \
  | python3 -c "
import sys, json
data = json.load(sys.stdin)
for r in data['result']:
    proxy = 'Proxied' if r['proxied'] else 'DNS only'
    print(f\"{r['name']:40s} -> {r['content']:16s} {proxy}  (id: {r['id']})\")
"
```

### Find a specific record by name

```bash
RECORD_NAME="app.example.com"

RECORD_ID=$(curl -s -X GET \
  "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/dns_records?type=A&name=$RECORD_NAME" \
  -H "Authorization: Bearer $CF_API_TOKEN" \
  -H "Content-Type: application/json" \
  | python3 -c "import sys, json; print(json.load(sys.stdin)['result'][0]['id'])")

echo "Record ID: $RECORD_ID"
```

### Update an A record (IP change)

```bash
RECORD_ID="record-id-from-previous-step"
NEW_IP="91.142.84.40"

curl -s -X PUT \
  "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/dns_records/$RECORD_ID" \
  -H "Authorization: Bearer $CF_API_TOKEN" \
  -H "Content-Type: application/json" \
  --data "{
    \"type\": \"A\",
    \"name\": \"app.example.com\",
    \"content\": \"$NEW_IP\",
    \"ttl\": 1,
    \"proxied\": true
  }" | python3 -m json.tool
```

> **PATCH** is also supported — updates only the provided fields. **PUT** requires all mandatory fields (type, name, content, ttl, proxied).

### Delete an A record

```bash
RECORD_ID="record-id-to-delete"

curl -s -X DELETE \
  "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/dns_records/$RECORD_ID" \
  -H "Authorization: Bearer $CF_API_TOKEN" \
  -H "Content-Type: application/json" \
  | python3 -m json.tool
```

---

## Utility script

### cf-dns.sh — manage A records with one command

```bash
#!/usr/bin/env bash
# cf-dns.sh — Cloudflare A records management
# Usage:
#   ./cf-dns.sh list <domain>
#   ./cf-dns.sh create <domain> <subdomain> <ip> [proxied]
#   ./cf-dns.sh update <domain> <subdomain> <new-ip> [proxied]
#   ./cf-dns.sh delete <domain> <subdomain>
#   ./cf-dns.sh ip <domain> <subdomain>           # show current IP

set -euo pipefail

CF_API="${CF_API_URL:-https://api.cloudflare.com/client/v4}"

cf_get() {
  curl -s -H "Authorization: Bearer $CF_API_TOKEN" -H "Content-Type: application/json" "$@"
}

cf_post() {
  curl -s -X POST -H "Authorization: Bearer $CF_API_TOKEN" -H "Content-Type: application/json" "$@"
}

cf_put() {
  curl -s -X PUT -H "Authorization: Bearer $CF_API_TOKEN" -H "Content-Type: application/json" "$@"
}

cf_delete() {
  curl -s -X DELETE -H "Authorization: Bearer $CF_API_TOKEN" -H "Content-Type: application/json" "$@"
}

get_zone_id() {
  local domain="$1"
  cf_get "$CF_API/zones?name=$domain" \
    | python3 -c "import sys, json; r=json.load(sys.stdin)['result']; print(r[0]['id'] if r else '')"
}

get_record_id() {
  local zone_id="$1" name="$2"
  cf_get "$CF_API/zones/$zone_id/dns_records?type=A&name=$name" \
    | python3 -c "import sys, json; r=json.load(sys.stdin)['result']; print(r[0]['id'] if r else '')"
}

cmd_list() {
  local domain="$1"
  local zone_id
  zone_id=$(get_zone_id "$domain")
  [[ -z "$zone_id" ]] && { echo "Zone not found: $domain"; exit 1; }

  cf_get "$CF_API/zones/$zone_id/dns_records?type=A" \
    | python3 -c "
import sys, json
data = json.load(sys.stdin)
if not data['result']:
    print('No A records found')
for r in data['result']:
    proxy = 'Proxied' if r['proxied'] else 'DNS only'
    print(f\"{r['name']:45s} -> {r['content']:16s} [{proxy}]\")
"
}

cmd_create() {
  local domain="$1" subdomain="$2" ip="$3"
  local proxied="${4:-true}"
  local zone_id name

  zone_id=$(get_zone_id "$domain")
  [[ -z "$zone_id" ]] && { echo "Zone not found: $domain"; exit 1; }

  # If subdomain = @ or domain, use @
  if [[ "$subdomain" == "@" || "$subdomain" == "$domain" ]]; then
    name="@"
  else
    name="$subdomain"
  fi

  # Check if it already exists
  local existing
  existing=$(get_record_id "$zone_id" "${subdomain}.${domain}")
  if [[ -n "$existing" ]]; then
    echo "Record already exists (ID: $existing). Use 'update' command."
    exit 1
  fi

  cf_post "$CF_API/zones/$zone_id/dns_records" \
    --data "{\"type\":\"A\",\"name\":\"$name\",\"content\":\"$ip\",\"ttl\":1,\"proxied\":$proxied}" \
    | python3 -c "
import sys, json
r = json.load(sys.stdin)
if r['success']:
    d = r['result']
    print(f\"Created: {d['name']} -> {d['content']} (proxied: {d['proxied']})\")
else:
    print(f\"Error: {r['errors']}\")
"
}

cmd_update() {
  local domain="$1" subdomain="$2" new_ip="$3"
  local proxied="${4:-true}"
  local zone_id record_id fqdn name

  zone_id=$(get_zone_id "$domain")
  [[ -z "$zone_id" ]] && { echo "Zone not found: $domain"; exit 1; }

  if [[ "$subdomain" == "@" || "$subdomain" == "$domain" ]]; then
    fqdn="$domain"
    name="@"
  else
    fqdn="${subdomain}.${domain}"
    name="$subdomain"
  fi

  record_id=$(get_record_id "$zone_id" "$fqdn")
  [[ -z "$record_id" ]] && { echo "Record not found: $fqdn. Use 'create' command."; exit 1; }

  cf_put "$CF_API/zones/$zone_id/dns_records/$record_id" \
    --data "{\"type\":\"A\",\"name\":\"$name\",\"content\":\"$new_ip\",\"ttl\":1,\"proxied\":$proxied}" \
    | python3 -c "
import sys, json
r = json.load(sys.stdin)
if r['success']:
    d = r['result']
    print(f\"Updated: {d['name']} -> {d['content']} (proxied: {d['proxied']})\")
else:
    print(f\"Error: {r['errors']}\")
"
}

cmd_delete() {
  local domain="$1" subdomain="$2"
  local zone_id record_id fqdn

  zone_id=$(get_zone_id "$domain")
  [[ -z "$zone_id" ]] && { echo "Zone not found: $domain"; exit 1; }

  if [[ "$subdomain" == "@" || "$subdomain" == "$domain" ]]; then
    fqdn="$domain"
  else
    fqdn="${subdomain}.${domain}"
  fi

  record_id=$(get_record_id "$zone_id" "$fqdn")
  [[ -z "$record_id" ]] && { echo "Record not found: $fqdn"; exit 1; }

  cf_delete "$CF_API/zones/$zone_id/dns_records/$record_id" \
    | python3 -c "
import sys, json
r = json.load(sys.stdin)
print('Deleted' if r['success'] else f\"Error: {r['errors']}\")
"
}

cmd_ip() {
  local domain="$1" subdomain="$2"
  local zone_id record_id fqdn

  zone_id=$(get_zone_id "$domain")
  [[ -z "$zone_id" ]] && { echo "Zone not found: $domain"; exit 1; }

  if [[ "$subdomain" == "@" || "$subdomain" == "$domain" ]]; then
    fqdn="$domain"
  else
    fqdn="${subdomain}.${domain}"
  fi

  cf_get "$CF_API/zones/$zone_id/dns_records?type=A&name=$fqdn" \
    | python3 -c "
import sys, json
r = json.load(sys.stdin)['result']
if r:
    d = r[0]
    proxy = 'Proxied' if d['proxied'] else 'DNS only'
    print(f\"{d['name']} -> {d['content']} [{proxy}]\")
else:
    print('Record not found')
"
}

# -- CLI ------------------------------------------------------
COMMAND="${1:-}"
shift || true

case "$COMMAND" in
  list)   cmd_list "$@" ;;
  create) cmd_create "$@" ;;
  update) cmd_update "$@" ;;
  delete) cmd_delete "$@" ;;
  ip)     cmd_ip "$@" ;;
  *)
    echo "Usage: $0 {list|create|update|delete|ip} <domain> [subdomain] [ip] [proxied]"
    echo ""
    echo "Examples:"
    echo "  $0 list example.com"
    echo "  $0 create example.com app 91.142.84.40 true"
    echo "  $0 create example.com @ 91.142.84.40"
    echo "  $0 update example.com app 1.2.3.4"
    echo "  $0 delete example.com old-subdomain"
    echo "  $0 ip example.com app"
    exit 1
    ;;
esac
```

### Using the script

```bash
# Set the token
export CF_API_TOKEN="your-token"

# List all A records
./cf-dns.sh list example.com

# Create app.example.com -> 91.142.84.40
./cf-dns.sh create example.com app 91.142.84.40

# Create example.com -> 91.142.84.40 (root domain)
./cf-dns.sh create example.com @ 91.142.84.40

# Show the IP
./cf-dns.sh ip example.com app

# Update the IP
./cf-dns.sh update example.com app 1.2.3.4

# Delete
./cf-dns.sh delete example.com old-subdomain
```

---

## Proxy vs DNS-only

| Parameter | Proxied | DNS only |
|---|---|---|
| Cloudflare CDN | Yes | No |
| SSL (Auto) | Yes | Must configure on the server |
| DDoS Protection | Yes | No |
| Caching | Yes | No |
| Hide server IP | Yes | No (IP visible in WHOIS-like queries) |
| TTL | Auto (1) | Manual (300–86400) |
| Update time | Instant | Up to TTL |
| Real IP in logs | Requires `CF-Connecting-IP` | Client IP directly |

### When to use which

- **Proxied** — all public sites, landing pages, blogs (default)
- **DNS only** — servers where the Cloudflare proxy interferes (WebSocket, long-polling, ports other than 80/443, mail, FTP)

> With `proxied: true` Cloudflare only proxies ports **80** and **443**. Other ports (3000, 5432, etc.) are not proxied. That is why Docker containers are proxied via Nginx (HestiaCP), not directly via Cloudflare.

---

## Typical scenario when deploying a new Astro site

```bash
# 1. Create an A record for the new subdomain
./cf-dns.sh create example.com astrosite 91.142.84.40 true

# 2. Wait for propagation (usually instant when proxied)
dig astrosite.example.com

# 3. On the server: add the domain in HestiaCP, configure Nginx proxy
#    for the Astro container or static dist/ (see deploy.md)

# 4. Enable SSL in Cloudflare (Edge Certificates → Always Use HTTPS)

# 5. Verify
curl -I https://astrosite.example.com
```

---

## Common operations

### Bulk IP update (server change)

```bash
DOMAIN="example.com"
OLD_IP="91.142.84.40"
NEW_IP="10.20.30.40"

ZONE_ID=$(get_zone_id "$DOMAIN")

# Get all A records with the old IP
curl -s -X GET \
  "$CF_API/zones/$ZONE_ID/dns_records?type=A&content=$OLD_IP" \
  -H "Authorization: Bearer $CF_API_TOKEN" \
  | python3 -c "
import sys, json
records = json.load(sys.stdin)['result']
for r in records:
    print(f\"{r['id']} {r['name']}\")
" | while read -r record_id name; do
  echo "Updating $name..."
  curl -s -X PATCH \
    "$CF_API/zones/$ZONE_ID/dns_records/$record_id" \
    -H "Authorization: Bearer $CF_API_TOKEN" \
    -H "Content-Type: application/json" \
    --data "{\"content\":\"$NEW_IP\"}" \
    | python3 -c "import sys, json; r=json.load(sys.stdin); print('OK' if r['success'] else r['errors'])"
done
```

### Switch proxied → DNS-only (and back)

```bash
RECORD_ID="..."
ZONE_ID="..."

# DNS-only
curl -s -X PATCH \
  "$CF_API/zones/$ZONE_ID/dns_records/$RECORD_ID" \
  -H "Authorization: Bearer $CF_API_TOKEN" \
  -H "Content-Type: application/json" \
  --data '{"proxied": false, "ttl": 300}'

# Back to proxied
curl -s -X PATCH \
  "$CF_API/zones/$ZONE_ID/dns_records/$RECORD_ID" \
  -H "Authorization: Bearer $CF_API_TOKEN" \
  -H "Content-Type: application/json" \
  --data '{"proxied": true, "ttl": 1}'
```

---

## Cloudflare SSL modes

With `proxied: true` SSL works in several modes:

| Mode | Description | Recommendation |
|---|---|---|
| **Full (Strict)** | Cloudflare → server: verifies the SSL cert | For HestiaCP with Let's Encrypt |
| **Full** | Cloudflare → server: SSL exists but not verified | Quick setup |
| **Flexible** | Cloudflare → server: HTTP (no SSL) | Not recommended |

**Recommendation**: use **Full (Strict)**. The server has Let's Encrypt installed via HestiaCP — Cloudflare will verify the cert validity.

---

## API response — structure

Successful response:
```json
{
  "success": true,
  "result": {
    "id": "372e67954025e0ba6aaa6d586b9e0b59",
    "type": "A",
    "name": "app.example.com",
    "content": "91.142.84.40",
    "proxied": true,
    "ttl": 1,
    "locked": false,
    "created_on": "2024-01-15T10:00:00Z",
    "modified_on": "2024-01-15T10:00:00Z"
  }
}
```

Error response:
```json
{
  "success": false,
  "errors": [
    {
      "code": 1004,
      "message": "DNS validation error: A record already exists with this name"
    }
  ]
}
```

### Common errors

| Code | Cause | Solution |
|---|---|---|
| 1004 | Record already exists | Use `update` instead of `create` |
| 81057 | Invalid Zone ID | Verify the Zone ID via the API |
| 6003 | Invalid API token | Verify the token |
| 1034 | CNAME/A record for the root domain conflicts | Delete the conflicting record |
| 1002 | Record limit exceeded | Delete unused records |

---

## Rate Limits

The Cloudflare API limits the number of requests:

- **1200 requests / 5 minutes** for the Free plan
- On exceed: HTTP 429, need to wait

The `cf-dns.sh` script does not make bulk requests — limits are not an issue for normal work.

---

## Environment variables

```env
# Cloudflare API (required)
CF_API_TOKEN=your-api-token-here

# Or alternatively (less secure)
CF_API_KEY=your-global-api-key
CF_EMAIL=your-email@example.com

# Default for new records
DEFAULT_SERVER_IP=91.142.84.40
```

---

## Checklist before working with DNS

- [ ] API Token created with permissions Zone → DNS → Edit + Zone → Read
- [ ] Domain delegated to Cloudflare (nameservers at Cloudflare)
- [ ] Zone ID known (Dashboard or via the API)
- [ ] Server IP is current (`91.142.84.40` or another)
- [ ] SSL mode set to: Full (Strict)
- [ ] Always Use HTTPS enabled in Cloudflare
- [ ] After creating the record: `dig` or `curl` checks availability

---

## Related Skills

- **[deploy.md](./deploy.md)** — deploy to server (HestiaCP + Docker)
- **[astro.md](./astro.md)** — generating Astro sites (deploy + DNS)
- **[architecture.md](./architecture.md)** — stack, architecture
