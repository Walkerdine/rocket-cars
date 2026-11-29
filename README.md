# Rocket Cars — WebGL WebRTC Demo

Playable browser build of **Rocket Cars**, ported to Unity WebGL with peer-to-peer WebRTC multiplayer (including browser hosting), public lobbies, and Cloudflare Workers + Realtime TURN signaling.

**[Play in Browser](https://walkerdine.github.io/rocket-cars/)**

## How to Play Together
1. Click **Play → Host** to start a public match (your room code appears in the top-right corner).
2. Friends can open the same link, click **Play → Join**, and select your room from **Public Lobbies**, click **Quickplay**, or enter the room code.
3. *Note:* If the WebGL host switches browser tabs, the match automatically pauses until they return.

## Controls
- **W / S** — Accelerate / Brake (Pitch in air)
- **A / D** — Steer
- **Q / E / Right Click** — Air Roll
- **F** — Toggle Ball Cam
- **Left Mouse** — Boost / Rocket
- **Space** — Jump / Air Flip
- **Esc** — Pause Menu

## Tech Stack
- **Engine / Networking:** Unity + [Netick 2](https://github.com/NetickNetworking/NetickForUnity)
- **Transport:** Custom WebRTC DataChannel transport (`dc-unity` + `netick-webrtc`)
- **Signaling & NAT Traversal:** Cloudflare Workers + Durable Objects + Cloudflare Realtime STUN/TURN

## Credits & License
Original Rocket Cars sample by [Karrar / Netick](https://github.com/NetickNetworking) (MIT License — see [LICENSE](LICENSE)). Third-party assets retain their respective original licenses.
