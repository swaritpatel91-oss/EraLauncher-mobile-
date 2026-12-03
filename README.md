# ERA Launcher Mobile — v1.0.0

A polished, installable mobile companion/PWA for the ERA Launcher ecosystem. It is designed mobile-first and can be hosted as a static website (GitHub Pages, Netlify, Cloudflare Pages, or any HTTPS static host).

## Included features

- Responsive, dark-purple ERA interface with mobile bottom navigation and safe-area support.
- Live Modrinth project search: mods, modpacks, shaders and resource packs.
- Modrinth project cards, download/follower counts and device-local favorites.
- Local profile notes with Minecraft version selection.
- Live Java Edition version metadata from Mojang's public version manifest; release/snapshot filter.
- Assign a version to a local profile.
- Preferences: compact cards and accent glow.
- Export local profile/favorite/preferences data to JSON.
- PWA manifest, app icon, offline shell cache and service worker.
- Accessibility labels, loading states, empty/error states and retry actions.

## Important scope note

This is a **mobile companion / PWA**, not a native Minecraft Java launcher. It does not download game files, authenticate Microsoft accounts, install mods into a game directory, or execute Minecraft. The profile manager stores configuration notes in the browser. This is intentionally stated in the UI; do not market it as a functioning Minecraft game launcher or as an APK.

## Run locally

A service worker requires localhost or HTTPS. From this folder run:

```bash
python -m http.server 8080
```

Then open `http://localhost:8080` on the same device/network. For a phone, use your computer's LAN IP and allow the local server through your firewall.

## Publish (GitHub Pages)

1. Create a repository for the mobile companion.
2. Upload the contents of this folder to the repository root.
3. In repository Settings → Pages, publish from the main branch and root folder.
4. Open the HTTPS Pages URL on Android Chrome.
5. Chrome menu → **Install app** / **Add to Home screen**.

PWA installation requires HTTPS (localhost is allowed for development). The service worker caches the app shell; Modrinth/Mojang data still requires an internet connection.

## APIs and privacy

- Mod search: `https://api.modrinth.com/v2/search`
- Version metadata: `https://launchermeta.mojang.com/mc/game/version_manifest_v2.json`
- No API key is embedded and no ERA backend is required.
- Profiles, favorites and preferences remain in the browser's local storage unless the user exports them. No analytics or account tracking is included.
- Modrinth API usage includes a simple User-Agent. Review Modrinth's current API terms and rate limits before public deployment.

## Release checklist

- [ ] Replace/confirm the official community and support URLs before public promotion.
- [ ] Test on current Android Chrome and at least one iOS browser.
- [ ] Confirm Modrinth API requests work from the selected host (CORS/network).
- [ ] Review accessibility, privacy policy and terms for your public release.
- [ ] Use a branded domain and HTTPS.

## Credits

ERA Launcher is an independent project. Minecraft is a trademark of Mojang Studios. This project is not affiliated with, endorsed by, or sponsored by Mojang Studios or Microsoft. Modrinth is an independent service; project data is retrieved from its public API.
