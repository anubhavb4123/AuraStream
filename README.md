# AuraStream

A modern, browser-based video streaming application that plays directly from publicly accessible HTTP/HTTPS video URLs. AuraStream combines an Express streaming proxy with a responsive vanilla JavaScript player, adaptive buffering, Media Source Extensions, and native browser playback fallback.

## Features

- **Instant streaming:** Paste a direct video URL and start playing without downloading the file.
- **Chunk-based playback:** Uses Media Source Extensions (MSE) for range-based chunk streaming where supported.
- **Native playback fallback:** Automatically switches to native `<video>` range streaming when MSE is unavailable or cannot be used.
- **Adaptive buffering:** Dynamically adjusts chunk sizes and monitors network speed to improve playback reliability.
- **Custom video controls:** Play/pause, seek, volume, mute, playback speed, and fullscreen controls.
- **Keyboard shortcuts:** Common controls without leaving the video page.
- **Stream history:** Keeps up to 10 recently streamed URLs in browser local storage.
- **Clipboard support:** Paste URLs directly from the system clipboard.
- **Buffer and network indicators:** Displays buffer health and estimated connection speed.
- **Proxy security:** Blocks private/local addresses, unsupported protocols, oversized URLs, web pages, and scripts.
- **Responsive interface:** Glass-style landing page and player experience across desktop and mobile screens.

## Supported Formats

AuraStream includes support for these common video MIME types:

- MP4 (`video/mp4`)
- WebM (`video/webm`)
- Ogg (`video/ogg`)
- Matroska (`video/x-matroska`)

Actual format support depends on the source server and codecs supported by the browser.

## Technology Stack

- **Frontend:** Vanilla JavaScript (ES modules), HTML5, CSS3
- **Build tool:** Vite
- **Player:** HTML5 `<video>`, Media Source Extensions, Fetch Range Requests
- **Backend proxy:** Node.js and Express
- **Deployment:** Firebase Hosting for the frontend; any Node.js hosting provider for the proxy
- **Security middleware:** CORS and Express Rate Limit

## Project Structure

```text
AuraStream/
├── public/
├── src/
│   ├── core/
│   │   ├── BufferManager.js
│   │   ├── NetworkMonitor.js
│   │   ├── StreamingEngine.js
│   │   └── URLValidator.js
│   ├── player/
│   │   ├── BufferIndicator.js
│   │   ├── Controls.js
│   │   ├── SeekBar.js
│   │   └── VideoPlayer.js
│   ├── styles/
│   ├── ui/
│   └── utils/
├── server.js
├── index.html
├── vite.config.js
├── firebase.json
├── .firebaserc
└── package.json
```

## How It Works

1. The frontend validates the submitted HTTP/HTTPS URL.
2. It sends a `HEAD` request through `/api/proxy` to obtain the media type, content length, and byte-range support.
3. If the media supports ranges and the browser supports MSE for the detected codec, the streaming engine fetches chunks and appends them to a `MediaSource` buffer.
4. Otherwise, it loads the proxied URL directly in the native video element.
5. Range requests allow seeking and progressive playback instead of requiring the complete file to be downloaded first.

## Prerequisites

- Node.js 18 or newer
- npm
- A direct, publicly accessible video URL
- Firebase CLI for Firebase deployment, if used

## Local Development

### 1. Clone the repository

```bash
git clone https://github.com/anubhavb4123/AuraStream.git
cd AuraStream
```

### 2. Install dependencies

```bash
npm install
```

### 3. Start the frontend and proxy

```bash
npm run dev
```

This starts:

- Vite frontend at `http://localhost:5173`
- Express proxy at `http://localhost:3001`

The Vite development server proxies `/api` requests to `http://localhost:3001`.

You can also start the services separately:

```bash
npm run server
npm run preview
```

## Environment Variables

### Frontend

Set `VITE_PROXY_URL` in `.env` or in the build environment:

```env
VITE_PROXY_URL=/api/proxy
```

For a separately deployed backend:

```env
VITE_PROXY_URL=https://your-backend.example.com/api/proxy
```

When left unset, AuraStream uses `/api/proxy`, which works with the Vite proxy during local development.

### Express Proxy

| Variable | Default | Description |
|---|---|---|
| `PORT` | `3001` | Port used by the Express proxy. |
| `FRONTEND_URL` | `*` | Allowed frontend origin. Set this to the deployed frontend origin in production. |

Example:

```env
PORT=3001
FRONTEND_URL=https://your-app.web.app
```

## Proxy API

### Stream media

```text
GET /api/proxy?url=<encoded-video-url>
HEAD /api/proxy?url=<encoded-video-url>
```

The endpoint forwards media headers and supports byte-range requests.

Example:

```text
http://localhost:3001/api/proxy?url=https%3A%2F%2Fexample.com%2Fvideo.mp4
```

### Health check

```text
GET /api/health
```

Example response:

```json
{
  "status": "ok",
  "service": "AuraStream Proxy",
  "timestamp": 1730000000000
}
```

## Security and Limitations

- The proxy accepts only HTTP and HTTPS media URLs.
- Localhost, loopback, private, and link-local addresses are blocked.
- URLs longer than 4096 characters and HTML/script-style paths are rejected.
- The proxy allows up to 120 requests per minute per client IP.
- The frontend blocks private URLs and URLs longer than 2048 characters before playback begins.
- Cross-origin and DRM-protected streams may not be playable in every browser.
- A direct media URL is required; embedded player pages, playlist APIs, and page URLs are not resolved.
- Streaming copyrighted or restricted content may require permission from the copyright holder.

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Space` or `K` | Play/pause |
| `M` | Mute/unmute |
| `F` | Enter/exit fullscreen |
| `←` / `→` | Seek backward/forward 10 seconds |
| `↑` / `↓` | Increase/decrease volume |
| `>` / `<` | Increase/decrease playback speed |

## Production Build

Create the frontend build:

```bash
npm run build
```

The compiled site is written to `dist/`.

Before building for production, set `VITE_PROXY_URL` to the public URL of the deployed Express proxy.

Preview the production frontend locally:

```bash
npm run preview
```

## Firebase Hosting Deployment

The repository includes Firebase Hosting configuration:

- Public directory: `dist`
- Rewrite: all routes to `/index.html`
- Default project: `aurastream4123`

Deploy from the project root:

```bash
npm install -g firebase-tools
firebase login
npm run build
firebase deploy
```

The Express proxy must be deployed separately and configured through `VITE_PROXY_URL` at build time.

## Express Proxy Deployment

Use any Node.js-compatible host, such as Render, Railway, Fly.io, or a VPS.

Set these environment variables on the hosting platform:

```text
PORT=<platform-provided-port>
FRONTEND_URL=https://your-firebase-site.web.app
```

Start command:

```bash
node server.js
```

Then build the frontend with:

```env
VITE_PROXY_URL=https://your-proxy.example.com/api/proxy
```

## Scripts

| Command | Description |
|---|---|
| `npm run dev` | Run Vite and the proxy concurrently. |
| `npm run server` | Start only the Express proxy. |
| `npm run build` | Build the frontend into `dist/`. |
| `npm run preview` | Preview the built frontend locally. |

## Troubleshooting

### CORS errors

Set `FRONTEND_URL` on the proxy to the exact deployed frontend origin. Separate the origin and path.

### Native playback fallback instead of MSE

This is normal when the media server does not advertise byte ranges, the codec is unsupported, or the browser does not support the required MSE MIME type.

### Video cannot be reached

Confirm that:

- The URL is a direct media URL.
- The source server is publicly reachable.
- The source uses HTTP or HTTPS.
- The source does not require authentication or signed cookies.
- The proxy can reach the source and is not timing out.

### Seek requests fail

The source server must support HTTP range requests and return `Accept-Ranges: bytes`. AuraStream falls back to native playback when range support is unavailable.

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Make focused, well-tested changes.
4. Open a pull request with a clear description and verification steps.

## Repository

- **GitHub:** https://github.com/anubhavb4123/AuraStream
