# WAM EXPERIENCE — Test Build 01

A standalone, static 3D showroom prototype. It is intentionally separate from the WAM Studio marketing website.

## Run locally

Because the scene uses JavaScript ES modules, serve this folder over HTTP rather than opening `index.html` directly.

```bash
python -m http.server 8080
```

Then open `http://localhost:8080`.

## Controls
- Desktop: click **Enter the experience**, then use WASD to move and mouse to look.
- Desktop: click a gallery display to open its information panel; press Escape to release the pointer.
- Android: use the lower-left joystick to move and drag the right side of the screen to look. Tap a display to open it.

## Deployment
This is a static site and can be deployed to a separate Cloudflare Pages project or another static host. Do not connect it to the WAM Studio homepage until the test checklist is approved.

## Before public launch
- Replace placeholder demo action with the approved isolated demo URLs.
- Add final WAM logo and approved brand assets.
- Test on target Android devices and desktop browsers.
- Run accessibility, performance, WebGL fallback, and network-failure checks.
- Add analytics only after privacy and consent requirements are decided.

No production credentials, customer data, payment processing, or external project integrations are included in this test build.
