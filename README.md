# Meta Tracking Deep Explorer

An interactive, four-dimensional exploration of how Meta's tracking pixel and cookie ecosystem works. Built as a privacy education tool.

![Meta Tracking Deep Explorer: the four synchronized panels (Perception, Structure, Source, Time) showing what Meta captures as you step through a page visit](docs/screenshot.png)

## Live Demo

**[View the demo](https://jameswniu.github.io/meta-tracking-explorer/)**

## Four Dimensions

### 1. Perception
Split-screen view: what the user sees (a normal event listing) vs what's actually happening underneath (real-time stream of cookie writes, network beacons, fingerprint harvesting, event tracking).

### 2. Structure
Byte-level anatomy of every Meta cookie: `_fbp`, `_fbc`, `fr`, `datr`. Click any segment to see what it encodes. Includes field tables and privacy impact analysis for each cookie.

### 3. Source
The full 8-step data chain from pixel installation to identity graph resolution. Covers client-side SDK, first-party cookie tricks, event firing, and the server-side Conversions API (CAPI) that bypasses all browser-level protections.

### 4. Time Continuity
A 90-day timeline showing how a single Eventbrite search becomes a permanent ad profile. Tracks cross-site correlation, device graph stitching, cookie renewal, deletion recovery, and server-side persistence.

## Key Takeaways

- `_fbp` is set as a **first-party cookie** under the visited domain, bypassing Safari ITP, Firefox ETP, and Chrome's third-party cookie deprecation
- The **Conversions API** sends hashed PII server-to-server, making ad blockers and cookie deletion ineffective
- Meta's server-side identity graph has **no expiry date**, unlike the 90-day cookie window
- Deleting cookies triggers **re-identification** through email hash, phone hash, and IP matching within seconds

## Tech Stack

Single-file vanilla HTML/CSS/JS. No dependencies. No build step.

## License

Apache-2.0
