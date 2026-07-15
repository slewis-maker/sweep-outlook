# MeRead for Outlook — install guide

One task-pane add-in, one codebase, runs in Outlook on Mac, Windows, and the web.

## What's in this folder

| File | Purpose |
|---|---|
| `taskpane.html` | The entire MeRead app (engine + Outlook integration, no dependencies) |
| `manifest.xml` | Tells Outlook where MeRead lives and puts the button in the ribbon |
| `icon-*.png` | Ribbon and store icons |
| `README.md` | This file |

## Try it right now (no Outlook needed)

Open `taskpane.html` in any browser. Outside Outlook it behaves as the standalone
MeRead page (paste box + demo), so you can test the full editing experience today.

## Step 1 — Host the folder (once, ~10 minutes)

Outlook loads add-ins from an HTTPS URL. Any static host works:

- **GitHub Pages** (free): create a repo, drop these files in, enable Pages in
  repo Settings → Pages. Your URL becomes `https://<user>.github.io/<repo>/`.
- Or any company static hosting / Azure Static Web Apps / Netlify.

Then open `manifest.xml` and find-and-replace **`https://YOUR-HOST`** with your
actual base URL (8 occurrences). That's the only edit the manifest needs.

## Step 2 — Add it to Outlook (once, ~2 minutes)

Add-ins attach to your **Microsoft account**, not the machine — install once and
it appears in Outlook on Mac, Windows, and outlook.office.com simultaneously.

**Outlook on the web / new Outlook for Windows or Mac:**
1. Open any message → **Apps** (grid icon) → **Add apps** → **Manage your apps**
   (or Settings → Manage add-ins, depending on version)
2. **My add-ins → Add a custom add-in → Add from file** (or *Add from URL* pointing at your hosted `manifest.xml`)
3. Accept the warning (it's your own add-in) → done

**Classic Outlook (Windows/Mac):** Home tab → **Get Add-ins** → **My add-ins** →
**Add a custom add-in → Add from file…** → select `manifest.xml`.

## Step 3 — Use it

1. Compose or reply to a message
2. Click **MeRead** in the ribbon/toolbar → the sidebar opens
3. **Load draft** → MeRead reads the body, fences off your signature and the
   quoted thread, and flags mechanics / style / AI tells
4. Click any sentence to edit it; **Enter** saves & advances, **Shift+Enter**
   goes back, **Esc** cancels
5. Edits write back to the draft automatically (or hit **Apply to draft**)

The coverage bar tells you when every sentence has been reviewed. Send.

## Org-wide rollout (optional)

A Microsoft 365 admin can deploy the same manifest to everyone:
**Microsoft 365 admin center → Settings → Integrated apps → Upload custom app**.
Every mailbox in the org then gets the MeRead button with no user action.

## Updating MeRead

The add-in is served fresh from your host each time the pane opens. To ship a
new version, just overwrite `taskpane.html` on the host — no reinstall, no
manifest change, everyone gets it on next open.

## Notes & limits

- Works in **compose** windows (new mail, reply, forward) — that's where editing happens.
- The signature/thread fence looks for Outlook's standard markers (`#Signature`,
  `#divRplyFwdMsg`, `#appendonsend`, `blockquote`). Exotic signatures may need a tweak.
- If a corporate policy blocks custom add-ins, IT can allow this one or deploy it centrally.
