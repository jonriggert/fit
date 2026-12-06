# fit.jonriggert.com — Cloudflare Transfer + GitHub Pages Setup

## 1. Transfer `jonriggert.com` from Porkbun → Cloudflare (~5 min)
Doing Cloudflare first saves a double DNS migration and adds **+1 full year** onto your ~Jan 4, 2027 expiration date (zero lost days, wholesale ~$10.44/yr renewal):

1. **Activate Cloudflare DNS immediately:**
   - In **Cloudflare Dashboard**, click **Add a domain** → `jonriggert.com` → select the **Free** plan.
   - Copy the 2 Cloudflare nameservers and paste them into **Porkbun** (`jonriggert.com` → **Authoritative Nameservers**). DNS goes live on Cloudflare in ~5–15 minutes.
2. **Start Registrar Transfer:**
   - In **Porkbun**, turn **Transfer Lock OFF** (and temporarily disable WHOIS privacy only if Cloudflare prompts for it) and copy your **Auth / EPP Code**.
   - In **Cloudflare** → **Domain Registration → Transfer Domains**, select `jonriggert.com`, paste the Auth Code, and confirm. *(In Porkbun's transfer email/dashboard, you can click "Approve/Expedite" so it finishes in ~15 min instead of waiting 5 days).*
3. **Add the `fit` Subdomain Record in Cloudflare DNS:**
   - **Type:** `CNAME`
   - **Name:** `fit`
   - **Target:** `<your-github-username>.github.io`
   - **Proxy status:** **DNS only (grey cloud)** — lets GitHub Pages automatically issue and renew the Let's Encrypt HTTPS certificate cleanly.

---

## 2. Publish the App Bundle to GitHub Pages (~2 min in Safari)
1. Go to `https://github.com/new` and create a **Public** repository named **`fit`**.
2. Click **uploading an existing file** and drag in everything inside this `fit-jonriggert-com/` folder (**including the `images/` folder** with all 24 `.jpg` frames, `index.html`, `manifest.webmanifest`, `icon.svg`, `CNAME`, and `.nojekyll`), then click **Commit changes**.
3. Go to **Settings → Pages**:
   - **Source:** `Deploy from a branch` → Branch `main` / `/ (root)` → **Save**.
   - Confirm **Custom domain** reads `fit.jonriggert.com` and check **Enforce HTTPS** once the cert finishes provisioning.

---

## 3. Garage NFC Tag & Home Screen (~1 min)
1. Write a standard **URL** record (via *NFC Tools* or Apple Shortcuts) to your single garage NFC sticker:
   - `https://fit.jonriggert.com/?nfc=1`
2. Open `https://fit.jonriggert.com` in Safari on your iPhone (and iPad if used in the garage) → **Share → Add to Home Screen**.

---

## 4. Later (Dec 21+ Post-Freeze): Connecting Your $10/mo Google Cloud Credits (`gemini-api`)
When you're ready to generate *Vacuum Game* 3D showroom textures, Lyria 3.5 70s game-show music, or *Slow Drip Café* media using your Google AI Pro $10/mo Cloud credits (zero Homebrew needed — installs one binary alongside `~/.local/bin/agy` and stores the key in macOS Keychain):
1. Create an API key at `https://aistudio.google.com/apikey` linked to your billed Google Cloud project.
2. Run:
   ```sh
   curl -fsSL https://raw.githubusercontent.com/google-gemini/gemini-api-cli/main/scripts/install.sh | bash
   ~/.local/bin/gemini-api configure --api-key "YOUR_KEY_HERE"
   ~/.local/bin/gemini-api whoami
   ```
