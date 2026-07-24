FROM ubuntu:24.04

ARG PUID=1000
ARG PGID=1000

ENV DEBIAN_FRONTEND=noninteractive \
    DISPLAY=:1 \
    HOME=/home/spotify

# Xvfb          - virtual display, so Spotify has something to render into
# x11vnc        - serves that display over VNC
# novnc/websockify - turns VNC into something a plain web browser can open
# supervisor    - keeps all of the above running together
# libpulse0/pulseaudio-utils - lets Spotify play audio through the HOST's
#   PulseAudio/PipeWire server over a shared socket (see docker-compose.yml)
#
# NOTE: Spotify's current .deb needs a newer glibc than Ubuntu 22.04 ships,
# so this is built on 24.04 (glibc 2.39). Package names below use the
# *t64 suffix because 24.04 renamed several libs during its time64 ABI
# transition (libasound2 -> libasound2t64, libgtk-3-0 -> libgtk-3-0t64).
#
# NOTE: Spotify rotates their signing-key filename periodically. The one
# below (verified against the live signature on repository.spotify.com's
# InRelease file) is current as of this writing. If apt-get/gpg starts
# failing again later, see the README's troubleshooting section for how
# to find the current key.
RUN apt-get update && apt-get install -y --no-install-recommends \
        curl gnupg ca-certificates \
        xvfb x11vnc novnc websockify \
        supervisor dbus-x11 fluxbox \
        x11-utils imagemagick \
        fonts-liberation libasound2t64 libnss3 libgbm1 libgtk-3-0t64 \
        libpulse0 pulseaudio-utils \
    && curl -sS https://download.spotify.com/debian/pubkey_5384CE82BA52C83A.gpg \
        | gpg --dearmor -o /usr/share/keyrings/spotify.gpg \
    && echo "deb [signed-by=/usr/share/keyrings/spotify.gpg] https://repository.spotify.com stable non-free" \
        > /etc/apt/sources.list.d/spotify.list \
    && apt-get update && apt-get install -y --no-install-recommends spotify-client \
    && dbus-uuidgen --ensure \
    && rm -f /etc/machine-id \
    && dbus-uuidgen --ensure=/etc/machine-id \
    && apt-get purge -y curl gnupg \
    && apt-get autoremove -y \
    && rm -rf /var/lib/apt/lists/*

# Run the GUI as a non-root user (Spotify's Chromium-based UI is picky about
# root). UID/GID are configurable (build args above) so this account can be
# made to match your HOST user - required for it to have permission to open
# your host's PulseAudio socket and cookie file for audio passthrough.
#
# Ubuntu's 24.04 base image ships a built-in "ubuntu" user/group at 1000:1000,
# which collides with the common default PUID/PGID=1000. The block below
# removes whatever account (if any) already holds the target UID/GID before
# creating "spotify", so this works whether that's the default 1000 or a
# custom value from your host.
RUN set -eux; \
    if getent passwd ubuntu >/dev/null; then userdel -r ubuntu; fi; \
    if getent group ubuntu >/dev/null; then groupdel ubuntu; fi; \
    if getent group "${PGID}" >/dev/null; then groupdel "$(getent group "${PGID}" | cut -d: -f1)"; fi; \
    if getent passwd "${PUID}" >/dev/null; then userdel -r "$(getent passwd "${PUID}" | cut -d: -f1)"; fi; \
    groupadd -g "${PGID}" spotify; \
    useradd -m -u "${PUID}" -g "${PGID}" -s /bin/bash spotify; \
    mkdir -p /home/spotify/.config/spotify; \
    chown -R spotify:spotify /home/spotify

COPY supervisord.conf /etc/supervisor/conf.d/spotify.conf

EXPOSE 6080 5900

CMD ["/usr/bin/supervisord", "-n", "-c", "/etc/supervisor/supervisord.conf"]
