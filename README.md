# MediaForge TikTok pages

TikTok needs public HTTPS pages before an app can use Login Kit and the Content Posting API:

| File | Used as |
|---|---|
| `callback.html` | Login Kit **Redirect URI** (forwards the login back to the dashboard on this computer) |
| `index.html` | App **Web/Desktop URL** |
| `terms.html` | **Terms of Service URL** |
| `privacy.html` | **Privacy Policy URL** |

Publish this folder with GitHub Pages (a free public repository, Settings → Pages → deploy from the `main`
branch root). The step-by-step setup is in the dashboard's Guide, section "TikTok".

TikTok asks you to verify that you own these URLs (App page → URL properties → URL prefix): download the
signature file TikTok gives you, add it to this folder, push, then press Verify.
