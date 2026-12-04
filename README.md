<p align="center">
  <img src="logo.svg" alt="PDF Unlock logo" width="120" height="120" />
</p>

<h1 align="center">PDF Unlock</h1>

<p align="center">
  Remove password protection from PDF files entirely in your browser using WebAssembly.
</p>

## 🔓 [Live Demo](https://dorianmeric.github.io/pdf-unlock/)

Try it right now — no install, no signup, no upload:
**<https://dorianmeric.github.io/pdf-unlock/>**

Drop a PDF on the page and it is unlocked locally in your browser.

## Features

- Decrypt owner-password-protected PDFs (restricted permissions) without a password
- Decrypt user-password-protected PDFs with the correct password
- Shows encryption status and permission details before unlocking
- All processing runs client-side — files never leave your device

## Development

```bash
npm install
npm run dev
```

## Deployment

Pushes to `main` automatically deploy to GitHub Pages via the included workflow
(`.github/workflows/deploy.yml`), which builds `dist/` and publishes it to
<https://dorianmeric.github.io/pdf-unlock/>.

To redeploy without a code change, open *Actions → Deploy to GitHub Pages →
Run workflow*.

### Docker

```bash
./startDocker.sh        # docker compose up -d
# -> http://localhost:8191
```

Ports are set from the environment (shell or a `.env` file next to
`docker-compose.yml`):

| Variable         | Default | Meaning                                          |
| ---------------- | ------- | ------------------------------------------------ |
| `HOST_PORT`      | `8191`  | port published on the host                       |
| `CONTAINER_PORT` | `8191`  | port nginx listens on inside the container       |

`CONTAINER_PORT` is passed to the container as `PORT`; `nginx.conf.template` is
rendered with it on startup, so the same image can serve on any port:

```bash
HOST_PORT=9000 CONTAINER_PORT=8080 docker compose up -d --build
# or a single container
docker run -e PORT=8080 -p 9000:8080 pdf-unlock
```

## Built with

- [qpdf-wasm](https://github.com/neslinesli93/qpdf-wasm) — QPDF compiled to WebAssembly
- [Vite](https://vite.dev/)

## License

[MIT](LICENSE) © dorianmeric, Jonas Strassel
