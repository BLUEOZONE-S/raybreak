# Project: chmod-000.com setup

Goal: put a splash page live on chmod-000.com (Cloudflare) and enable Zero Trust.
Registrar and DNS: Cloudflare. The domain is already registered. WHOIS details are redacted by the registrar.

## Rules for the assistant
- The user logs in to Cloudflare. Never ask for or type passwords, 2FA codes or card details.
- Use the browser to navigate and click. Pause and ask before payment steps, deleting anything, or changing account settings not listed here.
- Menu names change. If a step doesn't match the screen, describe what is there and adapt.
- Report each step as done, blocked, or skipped, with the reason.

## Assets
- `index.html` in this folder: terminal-style "Permission denied" splash page (single file, no dependencies).
  - If it is missing, recreate a one-file dark terminal page: `$ chmod 000 chmod-000.com`, `cat: chmod-000.com: Permission denied`, "Nothing to see here yet."

## Steps

### 1. Publish with Cloudflare Pages
1. dash.cloudflare.com -> Workers & Pages -> Create application -> Pages -> Upload assets.
2. Project name: `chmod-000`.
3. Upload a folder containing only `index.html`, then Deploy.
4. Open the `*.pages.dev` link and confirm the page renders.

### 2. Attach the domain
1. Pages project -> Custom domains -> Set up a custom domain.
2. Add `chmod-000.com` and accept the DNS record Cloudflare proposes.
3. Optional: add `www.chmod-000.com` and a redirect to the apex.
4. Wait for status Active, then load https://chmod-000.com.

### 3. Baseline security (domain -> SSL/TLS and related)
- SSL/TLS mode: Full (strict).
- Always Use HTTPS: on.
- Confirm WHOIS privacy/redaction is on (Domain Registration -> Manage Domains).
- Confirm 2FA is on for the Cloudflare account (ask the user to do this).

### 4. Zero Trust (free plan)
1. Sidebar -> Zero Trust. Pick a team name (suggest `chmod000`).
2. Select the Free plan. A payment method may be requested. Stop and ask the user.
3. Add login method: One-time PIN.
4. Optional, only if the user says to lock the site: Access -> Applications -> Add -> Self-hosted
   - Domain: `chmod-000.com`
   - Policy: Allow, Include Emails = the user's own address.
   - Leave public until the user confirms.

## Later (not now)
- Move to a Raspberry Pi behind a Cloudflare Tunnel: `cloudflared tunnel create`, route DNS to the tunnel, no port forwarding needed.
- Email: Cloudflare Email Routing to forward addresses on the domain.

## Done when
- https://chmod-000.com loads the splash page over HTTPS.
- SSL/TLS is Full (strict) and Always Use HTTPS is on.
- Zero Trust is enabled with One-time PIN.
- A short summary lists what was done and anything skipped.
