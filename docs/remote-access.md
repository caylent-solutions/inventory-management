# Remote Access

By default the app is reached at `http://localhost:3000`. This guide covers the
case where the dev servers run on one machine (the **host**) and you open the app
from a **different** machine's browser — for example, running the servers on an
Ubuntu box and viewing them from a Windows laptop.

Two things have to be true for this to work:

1. The servers must **listen on all network interfaces**, not just loopback.
2. The host's **firewall** must allow inbound connections on the two ports.

## 1. The servers already listen on all interfaces

This is handled in the repo and needs no per-user action:

- **Backend** binds to `0.0.0.0:8001` (`server/main.py`).
- **Frontend** binds to all interfaces via `server.host: true` (`client/vite.config.js`).

The frontend also resolves the backend from the **same host the page was loaded
from** (`window.location.hostname`), so no hardcoded `localhost` URL breaks remote
access. There is nothing OS-specific here — it works the same whether the host is
Linux, macOS, or Windows.

To view the app remotely, open `http://<HOST_IP>:3000` in the remote browser,
where `<HOST_IP>` is the host machine's LAN IP address.

## 2. Open the firewall on the host (one-time, per machine)

This is a **one-time setup on the host machine**, separate from starting the app.
It requires administrator/root privileges and is **not** part of `/start` or the
startup scripts — firewall rules persist after the app stops and re-applying them
on every launch is the wrong lifecycle.

Apply the steps for the **host's** operating system. The machine running the
*browser* needs no firewall changes (browsers make outbound connections).

### Linux (Ubuntu / `ufw`)

Check whether the firewall is even active first:

```bash
sudo ufw status
```

If it reports `Status: inactive`, no change is needed. If it is active, allow the
two ports:

```bash
sudo ufw allow 3000/tcp
sudo ufw allow 8001/tcp
```

> On other Linux distributions the firewall may be `firewalld`
> (`sudo firewall-cmd --add-port=3000/tcp --add-port=8001/tcp`) or raw `iptables`.
> Use whichever your distribution ships.

### Windows (host) — elevated PowerShell

```powershell
New-NetFirewallRule -DisplayName "Dev 3000" -Direction Inbound -LocalPort 3000 -Protocol TCP -Action Allow
New-NetFirewallRule -DisplayName "Dev 8001" -Direction Inbound -LocalPort 8001 -Protocol TCP -Action Allow
```

### macOS (host)

The macOS Application Firewall is **per-application, not per-port** — you cannot
"open port 3000" on it. If it is enabled, allow the `node` and `python3.11`
binaries to accept incoming connections (macOS also prompts to allow them the
first time they bind). If the firewall is disabled, no change is needed:

```bash
/usr/libexec/ApplicationFirewall/socketfilterfw --getglobalstate
```

## Security note

Opening these ports exposes the dev servers to your network. This demo has **no
authentication** and **CORS is wide open** — fine for a trusted workshop LAN, but
do **not** expose these ports to the public internet. Only open the firewall on a
network you trust.
