# PublicWebCams

Map of publicly accessible camera feeds in Tel Aviv and Brussels. Ramat Hasharon: no verified public camera yet (see the Leads panel on the page).

Static Leaflet page: `index.html` reads `cameras.json` (map markers) and `leads.json` (unverified leads, not on the map). Tapping a marker opens an in-page viewer. Where the operator permits framing, the viewer shows the operator's own camera page in place (their player, ads and branding). Where the operator blocks embedding or hotlinking (OpenCCTV pages, Windy webcams), the camera stays a link-out. Brussels tries the official CC0 city stream and falls back to the city page when the browser blocks cross-site playback. No raw streams are copied or hotlinked.

Run locally: `python3 -m http.server`, then open http://localhost:8000

## Windy webcams (optional layer)
The "Load Windy webcams" panel lists Windy cameras within 25 km of the map centre (orange markers) using the Windy Webcams API v3. It needs a free key from https://api.windy.com/keys. Paste it with "Set API key"; it is kept in this browser's localStorage only and is never in the repo. Each camera opens Windy's own player in the in-page viewer (or its preview image linked to windy.com) and the page shows Windy's required courtesy line. Free-tier image links expire after about 10 minutes, so the list is fetched on every load.

## Sources
- Tel Aviv: BeachCam Israel camera pages (beachcam.co.il) and GoSurf Israel's Gordon Beach page, found through OpenCCTV listing pages and follow-up research. OpenCCTV pages and Windy webcams block framing, so cameras available only there link out.
- Brussels: City of Brussels webcams (opendata.brussels.be dataset `webcams`, CC0 1.0).
- Official city cams without an embed (Tel Aviv-Yafo beach cams, Brussels pages) are listed in `city-cams.json` and shown as links.
- Leads not used: Brussels Mobility traffic cameras (CC0 locations, but the WFS download returns 401 without a login as of 1 Dec 2026), Wallonia SPW Trafiroutes (outside Brussels).

## Credit
Idea inspired by https://github.com/bilawalsidhu/gods-eye-view (MIT). No code copied.
