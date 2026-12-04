# Kimmy

Kimmy is a 3D AI sparring partner who talks back fast, in voice and in body language.

This is prototype **P0**: a web page where you talk to a 3D character. She answers in Kimmy's personality, her mouth follows her voice, and on-screen numbers show how fast she responds. It runs in desktop and mobile browsers.

## How it works

| Part | What it does |
|---|---|
| **ElevenLabs Agents** (WebRTC) | Speech recognition, the LLM, turn-taking, barge-in, and Kimmy's voice (Flash v2), all in one session |
| `api/token.js` | Swaps the server-side API key for a short-lived conversation token, so the key never reaches the browser |
| **TalkingHead** (Three.js) | Renders the avatar, with idle motion, blinking, eye contact, moods and hand gestures |
| **HeadAudio** | Audio-driven lip sync: reads Kimmy's output audio in the browser and drives the Oculus viseme blendshapes |
| `src/behavior.js` | A client-side state machine (`listening → thinking → speaking`), so she reacts the moment you stop talking without waiting for the server. It also measures latency. |
| `src/kimmy.js` | Persona prompt plus the `set_mood` / `gesture` client tools. It's the single source for both the app and the agent setup script. |

The avatar is `public/kimmy.glb`, built from Pieter's Tripo model by `scripts/rig/build.py`: it adds a Mixamo-style skeleton (axes copied from TalkingHead's `avatars/brunette-t.glb`), skin weights, a lip cut with a mouth interior, and procedural ARKit + Oculus viseme blendshapes. Her eyes are painted, so blinks squash the eye and gaze doesn't move the pupils. Rebuild with `python3 scripts/rig/build.py <tripo.glb> public/kimmy.glb kimmy3` (needs numpy and Pillow, put TalkingHead's `brunette-t.glb` next to the script). The last argument picks the measured joint and face profile: `kimmy3` (current model, `models/Kimmy3.glb`: Tripo Ultra quad mesh with 4K PBR and normal maps; hair is told apart from the jacket by texture colour), `kimmy2` (earlier T-pose model) or `kimmy1` (first A-pose model). Tripo's own rig in Kimmy2.glb is not used: its bones have no rest pose and every vertex is weighted to the root. Load another avatar with `?avatar=<url-to-glb>` or `VITE_AVATAR_URL`.

## Holobox: Kimmy Flow (`public/holobox/`)

A separate, static player for the Holoconnects Holobox test (set 1: Kimmy minds her own business). It plays 16 pre-rendered 1080×1920 clips in a random, seamless running order: every clip starts and ends on one of four fixed poses, so any join is invisible. It needs no build step and no API key; Vite copies it as-is, so it is served at `/holobox/`.

- `/holobox/` is the control desk: running order, steering, pattern check and playlist export. **Open stage window** puts Kimmy alone in a second window (drag it to the second screen, double-click for fullscreen); the desk then becomes its remote.
- `/holobox/#stage-left` opens the stage directly, with no remote. It starts on its own, muted, with the picture turned 90° counter-clockwise. Also available: `#stage` (upright), `#stage-right`, `#stage-flip`. In the stage window, R cycles the rotation and F toggles fullscreen.
- The stage loads all clips into memory first (about 60 MB), so the network can't stall playback.
- **Remote from another device:** the desk's *Holobox remote* box shows an address like `/holobox/#stage-left-k7f3qa`. Open that on the Holobox; the desk (laptop or phone, any network) then pairs with it through the six-letter code and steers it. Pairing uses a WebRTC data channel, found through the free public PeerJS broker (`peerjs.min.js` 1.5.4 is vendored). The same browser keeps the same code; *New pairing code* makes a fresh one. In the stage, D goes back to the desk.


```bash
npm install
cp .env.example .env              # add ELEVENLABS_API_KEY
npm run create-agent              # creates the "Kimmy" agent and saves ELEVENLABS_AGENT_ID in .env
npm run dev                       # http://localhost:5173 (also on your LAN, for testing on a phone)
```

Run `npm run create-agent` again with `ELEVENLABS_AGENT_ID` set to push persona changes to the existing agent. To give Kimmy her own voice, design one in ElevenLabs (Voice Design), then set `KIMMY_VOICE_ID` and run the script again.

Phones need HTTPS for microphone access. Deploy to Vercel, which picks up `api/token.js` automatically, and set `ELEVENLABS_API_KEY` and `ELEVENLABS_AGENT_ID` there.

## The on-screen numbers

- **reacts**: time from the end of your speech to Kimmy's visible "thinking" reaction. This is local; the target is under 150 ms.
- **first audio**: time from the end of your speech to the start of her voice. The target is under 800 ms.
- **median**: the median first-audio time over the session.

## Known limits (P0)

- Lip sync taps the SDK's output analyser, so it can't be delayed to cancel HeadAudio's 50–100 ms processing lag. If the mouth looks late, the next step is to play the audio through TalkingHead with a matching delay.
- HeadAudio's viseme model is trained on English, but it works on any speech audio, Dutch included, with somewhat less accuracy.
- The agent language is set to English. Kimmy is told to answer in Dutch when the user speaks Dutch; set up proper language detection in the agent if needed.
