# Cesium 3D Tiles — Pricing & Implementation

## Background

Storylines uses **CesiumJS** (open-source rendering engine) with **Google Photorealistic 3D Tiles** as the map content source. These are two separate concerns:

- **CesiumJS** — the JavaScript library that renders the 3D globe, handles camera flights, markers, and story animations. Free and open source.
- **The tile provider** — the cloud service that streams the actual satellite imagery and 3D building meshes. This has a cost.

There are two viable providers for Google Photorealistic 3D Tiles:

---

## Option 1: Cesium Ion (current)

Cesium Ion is a cloud platform that hosts and re-serves Google Photorealistic 3D Tiles (asset ID `2275207`) alongside its own terrain and imagery data.

**Pricing (as of 2024–2025):**

| Plan | Monthly Cost | Data Streaming | Notes |
|---|---|---|---|
| Community | Free | 5 GB/month | Non-commercial only |
| Individual | ~$99/month | 100 GB/month | Commercial use |
| Enterprise | Custom | Unlimited | Volume pricing |

- Pricing is based on **GB streamed**, which scales with user traffic and time spent on map views
- Hard to predict without traffic data — a user watching a long story will stream significantly more than one who glances and leaves
- Asset 2275207 requires the Google Photorealistic 3D Tiles to be added to your Ion account from the [Ion Asset Depot](https://ion.cesium.com/assetdepot/2275207)

**Why we switched to Ion:** Google's Map Tiles API is currently blocked in EEA (European Economic Area) regions due to Digital Markets Act regulations, returning `PERMISSION_DENIED` regardless of API key status. Ion serves the same Google data without this restriction.

---

## Option 2: Google Map Tiles API (direct)

Google's own API for Photorealistic 3D Tiles, accessed directly via `tile.googleapis.com`.

**Pricing:**

| Usage | Cost |
|---|---|
| First $200/month | Free (Google Maps credit) |
| Per map session | ~$0.016–$0.02 per session |

- A "session" = one map load (valid for a period of time regardless of tile requests)
- Pay-as-you-go — scales directly and predictably with user count
- Likely cheaper than Ion at scale for a story-based app where users have one session per visit

**Current blocker:** EEA regional restriction. Worth contacting Google to check whether this can be lifted for commercial/publisher accounts before a commercial launch.

---

## Switching Between Providers

The implementation is controlled by a single environment variable and a one-line code change.

### Environment variables (`.env` / Netlify)

```
# Cesium Ion (current)
VITE_CESIUM_ION_TOKEN=your_ion_token_here

# Google direct (if switching back)
VITE_GOOGLE_MAPS_API_KEY=your_google_key_here
```

### Code — `src/components/cesium/useCesiumViewer.js`

**Cesium Ion (current):**
```js
Cesium.Ion.defaultAccessToken = import.meta.env.VITE_CESIUM_ION_TOKEN

// In tileset load:
Cesium.Cesium3DTileset.fromIonAssetId(2275207, { onlyUsingWithGoogleGeocoder: true })
```

**Google direct:**
```js
Cesium.GoogleMaps.defaultApiKey = import.meta.env.VITE_GOOGLE_MAPS_API_KEY

// In tileset load:
Cesium.createGooglePhotorealistic3DTileset()
```

When switching to Google direct, also remove the `onlyUsingWithGoogleGeocoder` option and add `showCreditsOnScreen: true` to the Viewer options (required by Google ToS).

---

## Recommendation for Commercial Launch

1. **Before launch** — contact Google to clarify EEA restriction options for your account type
2. **Benchmark traffic** — run Ion on the free/individual tier through beta to get real GB/month usage data
3. **Compare at scale** — with real session counts, model both costs. Google direct is typically more cost-efficient at high traffic; Ion's flat rate is more predictable at low-to-medium traffic
4. **Keep Ion as fallback** — even if switching to Google direct, maintain the Ion token and implementation path as a backup

---

## Related

- [Live Map Editor](Live-Map-Editor)
- [Globe Viewport Positioning](Globe-Viewport-Positioning)
- [Map Controls Cheatsheet](Map-Controls-Cheatsheet)
