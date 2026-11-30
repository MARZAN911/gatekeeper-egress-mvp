# Gatekeeper — QR Egress Inventory MVP

A simple, mobile-friendly demonstration of the finalized **Register | Scan | Check In** flow.

## Features

- **Register** equipment with required photo, name and description, plus category and storage location.
- Generate a **real, scannable QR code** for every newly registered item; print and attach it.
- **Scan** with the phone's rear camera; the name, description and photo appear **only after detection**. Confirm Existing or Defective.
- **Check In** manually by searching the inventory for damaged/unreadable QR codes. Mark Existing, Missing or Defective.
- **Egress sessions** with a compact date-based verification matrix (green check / red X / grey outline / dark defective).
- Duplicate check-ins within one session are prevented. Export your demonstration data as JSON.

## Run locally

Any static HTTP server works. For example:

```bash
python3 -m http.server 8080
```

Open http://localhost:8080 in a browser. For phone camera access, deploy over HTTPS (GitHub Pages is suitable).

## Publish on GitHub Pages

1. Create a GitHub repository named `gatekeeper-egress-mvp` (public for free Pages hosting on most plans).
2. Upload these three files (`index.html`, `style.css`, `app.js`) to the root of the `main` branch.
3. In the repository select **Settings → Pages → Build and deployment → Deploy from a branch**, choose **main / (root)**, and save.
4. Visit the Pages URL shown in Settings after the deployment completes.
5. Use a phone over HTTPS to grant camera access and scan a QR label printed from the Register tab.

## Important MVP limitations

This is a **demo without authentication or backend**. Photos and data are saved in browser `localStorage`, so **data does not synchronize across phones or computers** and can be lost if browser storage is cleared. New items are available only in the browser where registered. This is intentionally not a production inventory system or a shared audit log. Preloaded sample assets have no reference photo; newly registered items do.

QR scanning and generation use `html5-qrcode` and `qrcodejs` via CDNs, so the device needs an internet connection. Do not register sensitive or real operational inventory data in the public demonstration.

Next version: a shared data backend, persistent image storage, reviewer identity/approval, and audit trail.
