# Browser access to a home Ubuntu VM from a locked-down Chromebook

I wanted to use my Linux VM from my Chromebook without having to bring my laptop. I tried Chrome Remote Desktop first and got stuck at the Google sign-in, so I set up Tailscale Funnel to open my XFCE desktop through KasmVNC in a browser tab. The school tech guy said I could use it if I figured it out, and it loaded at school without an allowlist request.

I did all of this with the help of Claude, guiding me and helping me when I was wrong or got stuck on something.

## Security

I checked that KasmVNC was only listening on `127.0.0.1:8445`. The password is the only lock on the public URL, so I run `desk-off` when I'm done.

## Problems and fixes

### Black screen

The browser connected and showed a black screen. I cleared `WAYLAND_DISPLAY` and set `XDG_SESSION_TYPE` and `GDK_BACKEND` to `x11` in the startup file. I restarted the session and XFCE showed up in the browser.

### Terminal opened on the laptop

Clicking Terminal in XFCE opened the window on the laptop screen. I cleared `SESSION_MANAGER` and the old D-Bus address, then used `dbus-launch` to start `xfce4-session` with its own bus. The next terminal opened inside the browser tab.

Here's the full `~/.vnc/xstartup` from the VM. It includes both fixes.

```
#!/bin/sh
set -x
unset WAYLAND_DISPLAY
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
export XDG_SESSION_TYPE=x11
export GDK_BACKEND=x11
exec dbus-launch --exit-with-session xfce4-session
```

### Firefox failed to open

The error was `is not a snap cgroup`. [Launchpad bug 1951491](https://bugs.launchpad.net/bugs/1951491) explains that Snap uses the session bus to ask the user's systemd instance to set up a scope for the app. My best guess is that Snap couldn't reach that systemd instance from the private bus on my VM.

I kept the private bus and switched to Mozilla's Firefox Debian package. Firefox opened in XFCE after the switch. Follow the Ubuntu steps in [Mozilla's Firefox installation guide](https://support.mozilla.org/en-US/kb/install-firefox-linux), including adding the signing key and source and setting the APT pin before installing.

## Known limits

- There's still no audio.
- I have to start it manually after a reboot.
- The desktop buttons need work.

## Files

- `xstartup` is the startup script for the VNC desktop.
- `desk-on` starts the desktop and opens the public Funnel.
- `desk-off` closes the Funnel.# chromebook-vm-remote-desktop
