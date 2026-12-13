<p align="center">
  <img src="docs/assets/hero.svg" alt="WaveLink — send bytes with sound" width="100%">
</p>

<p align="center">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white">
  <img alt="Web Audio API" src="https://img.shields.io/badge/Web_Audio-native-0F766E?style=flat-square">
  <img alt="CRC-16" src="https://img.shields.io/badge/integrity-CRC--16-EA580C?style=flat-square">
  <img alt="Tests" src="https://img.shields.io/badge/tests-27_passing-15803D?style=flat-square">
</p>

<h3 align="center">A browser-native acoustic modem for sending short messages through speaker and microphone.</h3>

WaveLink turns bytes into audible or high-frequency tones, plays them through one device's speaker, and reconstructs the payload from another device's microphone. The whole signal path runs locally in the browser with TypeScript and the Web Audio API.

<p align="center">
  <img src="docs/screenshots/app-desktop.png" alt="WaveLink desktop interface showing a verified message, spectrogram, and activity log" width="680">
</p>

## What ships

- **Browser to browser over air.** No account, cloud service, socket, or network transport in the data path.
- **Three frequency tiers.** Start at 2 kHz for compatibility, then try 14.5 kHz or 18.5 kHz for a quieter link.
- **Synchronized MFSK modulation.** A 200 ms chirp finds the frame; 16 tone bins carry four-bit symbols.
- **Repeated coding.** Every payload nibble is sent three times and recovered by majority vote.
- **Integrity checking.** A CRC-16/CCITT-FALSE check discards corrupted frames.
- **Live diagnostics.** The interface shows received text, a microphone waterfall, band controls, and DSP events.

## Signal path

<p align="center">
  <img src="docs/assets/architecture.svg" alt="WaveLink sender, acoustic channel, receiver, and frame layout" width="100%">
</p>

The sender wraps the payload in a compact frame:

```text
┌─────────┬─────┬─────┬──────────────────┬────────┐
│ A5 5A   │ SEQ │ LEN │ PAYLOAD (0–64 B) │ CRC-16 │
└─────────┴─────┴─────┴──────────────────┴────────┘
```

That byte stream is converted to nibbles LSB first. Each nibble selects one of 16 tones, and each tone is repeated three times. On receive, an FFT-backed chirp correlator locates the start of the frame; Goertzel analysis ranks the tone candidates; majority voting reconstructs the nibbles; then the sequence, length, and checksum are validated before the text is displayed.

## Protocol at a glance

| Parameter | Implementation |
| --- | --- |
| Sample rate | 48 kHz mono |
| Modulation | 16-tone MFSK, 250 Hz spacing |
| Symbol duration | 50 ms, with raised-cosine edges |
| Frame sync | 200 ms linear chirp, 4 kHz sweep |
| Error coding | Every nibble repeated 3 times |
| Frame integrity | CRC-16/CCITT-FALSE, polynomial `0x1021` |
| Payload size | 64 bytes maximum per frame |
| Frequency tiers | `2000`, `14500`, `18500` Hz base |
| Payload rate | About 26.7 bit/s after 3× repetition, before frame overhead |
| Delivery mode in app | Direct one-way transmission |
| Optional protocol mode | ACK tone and stop-and-wait retry/ARQ |

## Run locally

Requirements: Node.js 20+ and a current Chromium, Edge, Firefox, or Safari build.

```bash
npm install
npm run dev -- --host
```

Vite starts an HTTPS development server. Open the printed URL on both devices. Because microphone access requires a secure context, accept or trust the self-signed development certificate on each device.

For a production build:

```bash
npm run build
node serve.mjs
```

`serve.mjs` is useful for a local production preview. For microphone use on another device, serve `dist/` from an HTTPS origin.

## Pair two devices

1. Open the same WaveLink URL on both devices.
2. Grant microphone permission when the browser asks.
3. Select the same frequency tier on both devices. The default `2000 Hz` tier is the compatibility fallback.
4. Type a message of up to 64 bytes on the sender and press **Send**.
5. Keep the devices facing each other, with their speaker and microphone separated by roughly 20–40 cm.

<table>
  <tr>
    <td width="62%" align="center"><img src="docs/screenshots/app-desktop.png" alt="WaveLink receiving a verified frame on desktop" width="100%"></td>
    <td width="38%" align="center"><img src="docs/screenshots/app-mobile.png" alt="WaveLink responsive mobile interface" width="100%"></td>
  </tr>
  <tr>
    <td align="center"><strong>Receiver view</strong><br>Message, waterfall, and DSP event trail</td>
    <td align="center"><strong>Responsive controls</strong><br>Band switching and diagnostics on small screens</td>
  </tr>
</table>

If the link is silent, start with the audible band. Laptop speakers and microphones vary greatly in their ability to reproduce 14.5–22.5 kHz content. See [DEMO.md](DEMO.md) for a setup checklist and demo script.

## Test the modem

```bash
npm test
```

The suite runs the modem over a deterministic simulated acoustic channel. It checks decoding at 20 dB and 5 dB SNR, phase-inverted input, streaming chunk boundaries, frame corruption and CRC rejection, duplicate suppression, retry behavior, microphone constraints, and UI state transitions.

```text
Test Files  7 passed (7)
Tests       27 passed (27)
```

## Project map

```text
src/
├── app/ui.ts             Browser controls, status, waterfall, event log
├── audio/
│   ├── calibration.ts    Frequency-tier decision and sweep measurement
│   └── link.ts           Web Audio capture/playback and browser transport
├── dsp/
│   ├── crc.ts            CRC-16/CCITT-FALSE
│   ├── frame.ts          Frame encoding, validation, and 64-byte limit
│   ├── modem.ts          Chirp sync, MFSK modulation, FFT/Goertzel decode
│   └── protocol.ts       Sequencing, receive buffering, ACK/ARQ support
└── main.ts               Browser entry point
```

## Limits

- The current UI sends one frame at a time, so text is limited to 64 bytes.
- The shipped browser path uses direct one-way transmission. ACK/ARQ code exists in `Protocol`, but the app does not enable it.
- High-frequency support depends on both devices' speakers, microphones, gain settings, and audio processing.
- A secure origin and microphone permission are required on every listening device.
- Payloads are plain bytes. This project does not add encryption, sender authentication, or a trust model.

---

<p align="center"><sub>Built around a simple idea: if speakers and microphones already exist, the network can too.</sub></p>
