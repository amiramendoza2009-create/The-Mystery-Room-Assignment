# Actual browser capture and verification — December 11, 2026

**Source:** [expanded-demo/index.html](https://github.com/amiramendoza2009-create/The-Mystery-Room/blob/main/expanded-demo/index.html), Git blob b6e69b33b91739574fbf968739ab9c0f41615e61. Local source was transcribed from the existing repository source; after removal of a trailing newline, the Git blob hash matched byte-for-byte. Capture recorded actual browser actions against that source using Chromium/Playwright, not an AI-generated video. Cursor highlighting was added only for visibility; game logic unchanged. Source footage 34.56s, paced slightly slower to 40s with continuous label; ad cut from seconds 12–30. Both silent (no music rights issues).

| Artifact | Runtime | Format | Git blob |
|---|---:|---|---|
| [Trailer](The_Mystery_Room_40s_Trailer.mp4) | 40.000 s | 1600×900, 25fps H.264 MP4 | b337a39834da036a6bafa1497fddeaa5c6453eeb |
| [Short ad](../03-business-and-release/ads/The_Mystery_Room_18s_Ad.mp4) | 18.000 s | 1600×900, 25fps H.264 MP4 | aa70638ca0225025fc9fd9547ed6b617803e6d1f |

Both files passed complete ffmpeg decoding, and captured browser frames were visually inspected. Binary hashes verified after upload. Video depicts note, library, book code, wrong/correct desk code, brass key, hidden door and archive clues. Five gameplay beats in a continuous screen recording, not five independently rendered camera shots. Text label on every frame: PLAYABLE PROTOTYPE | PLANNED GAME CONCEPT - NOT FINAL GAMEPLAY. This differs from the guide's example AI-generated concept label because no AI footage was used; the prototype is real and not the final game.

## Executed browser tests
- Locked library before note; note then library access; clue 0412.
- Wrong code rejected; correct code adds brass key; concealed door opens archive.
- Hint increments; read ledger and clock; 0735 opens hall.
- Truth ending gated on portrait letter; selecting letter then truth completes story; restart clears inventory.
- No JavaScript runtime errors in the executed browser sessions.

Previous 18 state-transition tests on expanded-demo engine also passed (see game repo). These are automated browser and logic checks, not genuine human peer review or all-device compatibility. No full commercial release or player analytics claimed.
