[README.md](https://github.com/user-attachments/files/35806009/README.md)
# Atelier Chess 3D

A responsive, statically hosted 3D web chess studio built with **Three.js**, **chess.js**, **Web Workers**, **WebRTC DataChannels**, and **Tailwind CSS**.

## Features

- **Sculpted 3D Chessboard & Pieces**: Multi-part Staunton pieces (`LatheGeometry` + `ExtrudeGeometry` crowns, battlements, and knight silhouettes) with `RoomEnvironment` PBR lighting, soft shadows, smooth pointer drag-and-drop, legal/capture/en-passant/castle target highlights, 3 board themes (`Classic Wood`, `Marble & Gold`, `Obsidian Dark`), and damped camera presets.
- **ELO-Scaled Web Worker Engine (600–2400 ELO)**: Alpha-beta + quiescence search inside `src/engine/chessWorker.ts` scaling depth, evaluation noise, blunder probability, and simulated thinking delay across Beginner to Master tiers without freezing the 3D viewport.
- **Username-Based Multiplayer (`src/network/`)**: Isolated `ChessPeerManager` using WebRTC `RTCPeerConnection` + `RTCDataChannel` with a pluggable `SignalingTransport` interface (`BroadcastChannelSignalingTransport` built in for instant multi-tab testing).
- **Post-Game Review & Stats (`src/analysis/reviewCalculator.ts`)**: Full ply-by-ply evaluation in the Web Worker computing White/Black Accuracy %, Estimated Performance ELO ("Game Rating"), Opening detection, Phase Breakdown (Opening / Middlegame / Endgame), Move Classifications (`!!`, `!`, `★`, `✓`, `○`, `Book`, `?!`, `?`, `✕`, `??`), clickable Eval Graph, 3D best-move arrow, Virtual Coach commentary, `"Retry Mistake"` mode, and `localStorage` career stats.
- **Non-Intrusive Ad Integration (`src/ads/adManager.ts`)**: Responsive bottom banner dock outside the 3D canvas zone plus a skippable between-match interstitial hook (`showBannerAd()`, `showInterstitialAd()`, `registerAdProvider()`).

---

## Deploying to GitHub Pages (100% Static)

`vite.config.ts` is pre-configured with `base: './'` so all JavaScript, CSS, and Web Worker bundles resolve cleanly whether hosted at a root domain or `https://<username>.github.io/<repo>/`.

```bash
npm install
npm run build
```

Deploy the generated `dist/` folder to GitHub Pages (via `gh-pages` or GitHub Actions `actions/upload-pages-artifact`).

---

## Connecting Live Multiplayer Signaling

Out of the box, `src/network/signaling.ts` provides `BroadcastChannelSignalingTransport` so you can test username challenges immediately across two browser tabs without a server.

To enable cross-device play on GitHub Pages, plug in one of the provided adapters before calling `registerUsername()`:

1. **WebSocket Broker** (e.g., Cloudflare Worker / PartyKit / Fly.io):
   ```ts
   import { WebSocketSignalingTransport } from './src/network/signaling';
   peerManager.setTransport(new WebSocketSignalingTransport('wss://your-broker.example.com'));
   ```
2. **Firebase Realtime Database or Supabase Realtime**:
   Implement `ExternalRealtimeAdapter` (`publish(topic, msg)` and `listen(topic, cb)`) and wrap it in `CustomRealtimeSignalingTransport`.

---

## Plugging In Ad Network Scripts

All ad hooks live in `src/ads/adManager.ts`. Include your provider script (AdSense, Poki, CrazyGames, or GameMonetize) in `index.html`, then register it on app startup:

```ts
import { registerAdProvider } from './src/ads/adManager';

registerAdProvider({
  name: 'Poki SDK',
  showBanner: (containerId) => {
    // Render your ad unit into document.getElementById(containerId)
  },
  showInterstitial: async () => {
    await window.PokiSDK.commercialBreak();
    return true;
  },
});
```
link https://arish931.github.io/Atelier-Chess-3D/