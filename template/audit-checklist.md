# Self-Audit Checklist (Caveat)

Run this against your **live** surface before calling something "done". Look at it like an attacker would.

## Exposure
- [ ] No internal files served publicly: `.env`, `.git/`, config files, deploy scripts, source. (Test: request them over HTTP — expect 404, not 200.)
- [ ] No secret, key, token, IP, or real credential committed to a **public** repo. (Grep history, not just the current tree.)
- [ ] No secret value printed in logs, error messages, or client responses.

## Endpoints
- [ ] Every admin/privileged endpoint requires authentication.
- [ ] Any public webhook/callback **verifies the sender** (shared secret or signature). If a secret is "optional", an unset secret must **reject**, not silently allow.
- [ ] Login / OTP / code-sending endpoints are rate-limited (per target) and brute-force-limited (max attempts), with a global cap to protect cost/quota.
- [ ] Contact/upload/form endpoints are throttled against flooding.
- [ ] Rate limits survive the real deployment (shared across workers / at the edge, not just in one process's memory).

## Access & transport
- [ ] Server login is key-only; password login disabled.
- [ ] The app binds locally and is reachable only behind a reverse proxy / CDN — not directly on a public IP.
- [ ] Client-supplied IP headers (`X-Forwarded-For`, `CF-Connecting-IP`) can't be spoofed to bypass limits (origin locked to the proxy/CDN).

## Recovery
- [ ] Every important file is in version control, or (if secret) in a secure backup with a written restore guide.
- [ ] Irreplaceable assets (signing keys, SSH keys) are backed up in two independent places.
- [ ] A from-scratch restore has actually been tested, not just assumed.

> Finding your own hole is cheap. Someone else finding it isn't.
