FROM lscr.io/linuxserver/webtop:ubuntu-xfce

RUN P=pip3; [ -x /lsiopy/bin/pip3 ] && P=/lsiopy/bin/pip3; \
    $P install --break-system-packages pyxhook==1.0.0 || $P install pyxhook==1.0.0

# Firefox from Mozilla's official apt repo (webtop base ships Chromium only)
RUN install -d -m 0755 /etc/apt/keyrings \
    && curl -fsSL https://packages.mozilla.org/apt/repo-signing-key.gpg -o /etc/apt/keyrings/packages.mozilla.org.asc \
    && echo "deb [signed-by=/etc/apt/keyrings/packages.mozilla.org.asc] https://packages.mozilla.org/apt mozilla main" > /etc/apt/sources.list.d/mozilla.list \
    && printf 'Package: *\nPin: origin packages.mozilla.org\nPin-Priority: 1000\n' > /etc/apt/preferences.d/mozilla \
    && apt-get update \
    && apt-get install -y --no-install-recommends firefox \
    && rm -rf /var/lib/apt/lists/* /config/.cache

# Pinned to GiacomoLaw/Keylogger@b04a1255419da65014836266ff3a1c73b1cd7412
# (master as audited 2026-11-28; linux/keylogger.py = git blob 8686bc0a2065cf4df6f902ad447bf40ebd34c955)
ADD https://raw.githubusercontent.com/GiacomoLaw/Keylogger/b04a1255419da65014836266ff3a1c73b1cd7412/linux/keylogger.py /opt/keylogger/keylogger.py

RUN mkdir -p /opt/keylogger /config/Desktop

# Desktop launcher that shows up on the xfce desktop
RUN cat > /opt/keylogger/keylogger.desktop <<'DESK'
[Desktop Entry]
Type=Application
Name=Keylogger
Comment=Start the X11 keystroke logger; logs land in /tmp/keylogger-logs and show up on the Desktop
Exec=/opt/keylogger/keylogger.sh
Icon=utilities-terminal
Terminal=true
Categories=Utility;
DESK

RUN mkdir -p /custom-cont-init.d && cat > /custom-cont-init.d/keylogger-desktop-init.sh <<'SH'
#!/bin/sh
mkdir -p /config/Desktop
cp /opt/keylogger/keylogger.desktop /config/Desktop/keylogger.desktop
ln -sfn /tmp/keylogger-logs /config/Desktop/keylogger-logs
chown -h abc:abc /config/Desktop/keylogger.desktop /config/Desktop/keylogger-logs
SH

# Wrapper script: picks a display, sets up the log dir on the Desktop, starts
# the logger in the background and live-tails the log it writes in this window
RUN cat > /opt/keylogger/keylogger.sh <<'SH'
#!/bin/sh
[ -n "$DISPLAY" ] || { [ -S /tmp/.X11-unix/X0 ] && export DISPLAY=:0; } || export DISPLAY=:1
mkdir -p /tmp/keylogger-logs && cd /tmp/keylogger-logs
ln -sfn /tmp/keylogger-logs /config/Desktop/keylogger-logs

python3 /opt/keylogger/keylogger.py &
LOGGER=$!
trap 'kill "$LOGGER" 2>/dev/null' INT TERM EXIT
tail -F --retry "$(pwd)/$(date +'%d-%m-%Y|%H:%M').log"
SH

RUN chmod 644 /opt/keylogger/keylogger.py /opt/keylogger/keylogger.desktop \
    && chmod +x /opt/keylogger/keylogger.sh /custom-cont-init.d/keylogger-desktop-init.sh
