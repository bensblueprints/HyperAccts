# Live website source snapshot — 2026-11-29

Verified origin: `hyperaccts.com` and `www.hyperaccts.com` resolve to `144.76.78.158`; nginx serves `/srv/hyperaccts/website`. This commit copies the live root-level website text into `website/`, preserving unrelated desktop source, blog content, documentation and examples.

Previous repository commit: `d269eb2b846e398b9a6f2f0ea58b3d6e1af47f8b`.

This is source preservation, **not a deployment or production-readiness claim**. Current nginx uses `try_files $uri $uri/ =404`, without a Node proxy. `/pricing` returns 404 even though `/pricing.html` exists. Frontend scripts request `/api/event` and `/api/create-checkout-session`; the copied server implements analytics, Stripe checkout/webhooks and licensed delivery using filesystem JSONL data, but no HyperAccts process or port 4180 listener was observed. Repair/replatform these flows and test with isolated credentials before deployment.

Excluded: `.env`, dependencies, runtime data/payment records, backups and compiled Windows installers. No credential values were copied. Existing installer ignore rules are retained; each production installer exceeds GitHub's normal 100 MiB file limit. **Both installers already exist as GitHub release assets and their remote SHA256 hashes match production exactly**, so duplicate binary uploads are unnecessary. v0.2.0 targets `feature/live-workflows-marketplace`, not main; this commit does not claim complete desktop 0.2.0 source verification.

Production installer metadata:

| File | Bytes |
|---|---:|
| `downloads/HyperAccts-Setup-0.1.0.exe` | 111255067 |
| `downloads/HyperAccts-Setup-0.2.0.exe` | 111382219 |

Release asset SHA256:
- v0.1.0 installer: `4af3d794e3fd70983321dd18070cef82c276025e955a37eee760f15489e4a7a3`
- v0.2.0 installer: `38feab3cdf8701f8e9dbf47aca6ddd0dd6f04483576c30ad2b2a6d93bf88eee4`

Do not expose `server.mjs`, `licensing.mjs`, environment files or data folders in a new static publish directory. Nginx currently denies `server.mjs` and dotfiles; a future deployment must use an explicit public-file allowlist. No production DNS or hosting settings were changed by this source snapshot.
