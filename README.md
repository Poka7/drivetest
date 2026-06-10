# MyCompany Drive

A lightweight web-based file manager that lets users log in, browse, upload, and download files stored on a self-hosted Raspberry Pi backend.

## Project Structure

| File | Purpose |
|------|---------|
| `index.html` | Login form and file manager UI |
| `script.js` | Client-side logic (auth, file listing, upload) |
| `style.css` | Page styling |

## Features

- **Login** – authenticates against the backend via `POST /login`
- **File listing** – fetches and displays available files via `GET /files`
- **File upload** – sends files to the backend via `POST /upload`
- **File download** – links to `GET /download/:filename` for direct download

## Configuration

The backend URL is hardcoded in `script.js` as `https://<raspberry-pi-tunnel-url>`. Replace every occurrence of `<raspberry-pi-tunnel-url>` with your actual tunnel URL (e.g. an ngrok or Cloudflare Tunnel endpoint pointing at your Raspberry Pi).

## Getting Started

1. Update `<raspberry-pi-tunnel-url>` in `script.js` with your backend URL.
2. Open `index.html` in a browser (or serve it with any static file server).
3. Log in with your credentials to access the file manager.

## Backend

The frontend expects a REST API with the following endpoints:

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/login` | Accepts `{ username, password }` JSON; returns `200` on success |
| `GET` | `/files` | Returns a JSON array of filenames |
| `POST` | `/upload` | Accepts `multipart/form-data` with a `file` field |
| `GET` | `/download/:filename` | Streams the requested file |
