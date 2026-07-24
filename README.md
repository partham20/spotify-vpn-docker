# Spotify (Docker) behind Windscribe VPN

Two containers:

- **gluetun** – connects to Windscribe (OpenVPN) and acts as the network gateway.
- **spotify** – the actual Spotify Linux client, running headless in a virtual
  display (Xvfb), viewable in any browser via noVNC. It has `network_mode:
  service:gluetun`, so it shares gluetun's network stack and can *only*
  reach the internet through the VPN tunnel — if the VPN drops, gluetun's
  built-in firewall blocks traffic rather than falling back to your normal
  connection (kill-switch behavior).

## 1. Get Windscribe OpenVPN credentials

Not your normal login. Log into windscribe.com, go to **My Account →
OpenVPN/IKEv2 config generator**, and note the generated username/password.

## 2. Configure

```bash
cp .env.example .env
# edit .env and fill in WINDSCRIBE_USER / WINDSCRIBE_PASSWORD / WINDSCRIBE_REGION
```

## 3. Build and run

```bash
docker compose up -d --build
```

First boot: gluetun needs to establish the VPN tunnel before the spotify
container starts (compose waits on `service_healthy`). Check progress with:

```bash
docker compose logs -f gluetun
```

## 4. Use it

Open **http://localhost:6080** in a browser → you'll see the noVNC screen
with Spotify running. Log in as usual; the login session persists across
restarts (stored in the `spotify-config` volume).

## Verify traffic is actually going through the VPN

```bash
docker exec gluetun wget -qO- https://ipinfo.io/ip
```

This should print a Windscribe exit IP, not your real one.

## Notes / limitations

- **Audio**: containers have no audio device by default, so sound won't
  play on your speakers out of the box — you'll see/control Spotify fine via
  noVNC, but hear nothing. If you need audio, the common fix is piping
  PulseAudio from the host into the container:
  ```yaml
  # add to the spotify service in docker-compose.yml
  environment:
    - PULSE_SERVER=unix:/run/user/1000/pulse/native
  volumes:
    - /run/user/1000/pulse:/run/user/1000/pulse
  ```
  (install `pulseaudio-utils` in the Dockerfile too). Skip this if you only
  need Spotify for browsing/queueing and will listen on another device.
- **Region names**: `SERVER_REGIONS` accepts Windscribe region/city names
  (e.g. `Netherlands`, `Germany`, `"US East"`). Full list is in the
  [gluetun Windscribe docs](https://github.com/qdm12/gluetun-wiki/blob/main/setup/providers/windscribe.md).
- Everything here is unofficial community tooling (gluetun for the VPN,
  Xvfb/noVNC for the GUI) — not something Spotify or Windscribe ship
  themselves, so expect occasional breakage if either changes their client.

## Stopping / cleaning up

```bash
docker compose down          # stop
docker compose down -v       # stop and wipe the saved Spotify login
```
