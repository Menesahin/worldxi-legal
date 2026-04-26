# TheCupXI Legal

Static site for TheCupXI privacy policy and terms of service.

## Deploy to GitHub Pages

1. Create new repo `Menesahin/worldxi-legal` on GitHub
2. Push these files:
   ```bash
   cd /Users/muhammedenessahin/Desktop/mobileprojects/worldxi-legal
   git init
   git add -A
   git commit -m "initial: privacy + terms"
   git branch -M main
   git remote add origin git@github.com:Menesahin/worldxi-legal.git
   git push -u origin main
   ```
3. Enable Pages: Settings → Pages → Source: `main` branch, root folder
4. URLs will be live in 1-2 minutes:
   - https://menesahin.github.io/worldxi-legal/
   - https://menesahin.github.io/worldxi-legal/privacy
   - https://menesahin.github.io/worldxi-legal/terms

## Custom URL paths

GitHub Pages serves `privacy.html` at `/privacy.html`. For clean `/privacy` URLs without the .html extension, either:
- Rename files: `privacy.html` → `privacy/index.html`
- OR use the .html paths in SettingsView

Current setup uses `/privacy.html` for simplicity.

## Migration to custom domain (Faz 5)

When `thecupxi.com` is acquired:
1. Add `CNAME` file with content `thecupxi.com`
2. Configure DNS: `thecupxi.com` CNAME → `menesahin.github.io` (GitHub Pages route)
   — OR — point A record to VPS `158.220.112.110` and let Caddy serve `/legal/*` from `worldxi-legal/`.
3. Update iOS app URLs to `https://thecupxi.com/privacy.html`
4. Or set up 301 redirect from github.io → thecupxi.com
