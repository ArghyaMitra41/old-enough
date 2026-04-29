# Agewise

A science-backed partner age range calculator based on evolutionary psychology research (Kenrick & Keefe, 1992; Buunk et al., 2008).

## Live demo

[https://agewise.netlify.app/](https://agewise.netlify.app/)

## Running locally

### Prerequisites
- [Node.js](https://nodejs.org) installed (for `npx`)

### Start the dev server

```bash
npx live-server
```

This opens the site at `http://127.0.0.1:8080` in your default browser and **auto-reloads on every file save**.

## Opening on your phone

Your phone must be on the **same Wi-Fi network** as your computer.

**1. Find your computer's local IP:**
```bash
ipconfig getifaddr en0
```
Example output: `192.168.1.42`

**2. On your phone**, open any browser and navigate to:
```
http://192.168.1.42:8080
```
Replace `192.168.1.42` with your actual IP from step 1.

> If the page doesn't load, check that your firewall isn't blocking port 8080:
> **System Settings → Network → Firewall → Options** and allow incoming connections for Node/npx.

## Author

Built for fun by [Arghya Mitra](https://arghyamitra.netlify.app/)
