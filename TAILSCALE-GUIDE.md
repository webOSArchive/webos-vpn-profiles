# Tailscale for legacy webOS — a mesh VPN on a 2011 TouchPad

This adds **Tailscale** to the VPN manager already built into webOS
(**Settings → VPN**). No patched apps, no replacement UI — the stock VPN
front-end grows a "Tailscale" connection type, and it behaves like any other
profile: tap to connect, tap to disconnect.

Underneath it is real Tailscale: WireGuard, NAT traversal (your TouchPad talks
*directly* to peers, not through a relay, when it can), exit nodes, subnet
routes and MagicDNS.

**Why you might prefer this to the OpenVPN agent:**

| | OpenVPN agent | Tailscale agent |
|---|---|---|
| Server to run | yes — a Pi with PiVPN | **none** |
| Port-forward on your router | yes | **no** |
| Extra packages on device | needs the TLS 1.3 / OpenSSL 1.1.1w package | **none** |
| Reaching other machines | whatever the Pi routes | every device on your tailnet |
| Roaming onto hotel Wi-Fi | works | works, and NAT traversal usually still finds a direct path |

Signing in happens on your phone or computer: the TouchPad shows a QR code and a
link, you approve it there, and the TouchPad connects.

---

## What you need

- An **HP TouchPad** on webOS 3.0.5, with **Preware** (or WebOS Quick Install)
  installed. Root/homebrew access is what Preware already gives you.
- A **Tailscale account** (the free plan is plenty) — or your own
  [Headscale](https://github.com/juanfont/headscale) server.
- About **25 MB** free on the media partition.

Not needed: a server, a static IP, a port-forward, dynamic DNS, or the
OpenSSL/TLS-1.3 package that the OpenVPN agent depends on. Tailscale ships as a
single static binary that carries its own modern TLS, so the device's ancient
system OpenSSL is simply not involved.

---

## Signing in

**You don't need to prepare anything.** The first time you connect, the TouchPad
shows a QR code and a short link (allow up to a minute for it to appear). Scan the code with your phone, or type the link
into any computer's browser, sign in to Tailscale and approve the device. The
TouchPad connects by itself a few seconds later.

(The TouchPad's own browser is from 2009 and can't display that page, which is
why the approval happens on another device.)

You do this **once**. The device then has its own login and reconnects without
asking. You'll only see the code again if:

- the device's login expires: Tailscale's default is **180 days**. To turn that
  off, open the [admin console](https://login.tailscale.com/admin/machines) →
  the TouchPad's **⋯** menu → **Disable key expiry**. If you lose the tablet,
  remove it on that same page;
- you uninstall the app, or remove the device from your tailnet.

### Optional: use an auth key instead

A key lets the device register without the approval step. Create one in the
[admin console](https://login.tailscale.com/admin/settings/keys) → **Settings →
Keys → Generate auth key**, leaving **Ephemeral** *off*. Then either paste it into
the **Auth key** box, or save it as `tailscale-authkey.txt` at the top level of
the TouchPad's USB drive and leave the box empty.

Auth keys last 90 days at most, but that only limits how long the key can *add*
devices. It doesn't disconnect a device that is already registered, so there is
no need to issue a new one every 90 days. The key is only used when the device
has no valid login of its own, and you can delete the file afterwards. If the key
turns out to be expired or already used, you get the QR code instead.

---

## Part 1 — Install the agent

### Option A (recommended): the `.ipk`

Grab `ipks/org.webosarchive.tailscale_1.78.1_all.ipk` from this repo, copy it to
the device, and install it with **Preware** or **WebOS Quick Install**.

> **Not `palm-install`.** The package's `postinst` has to run as root to place
> the agent in `/usr/lib/vpn/agents/`, and `palm-install` doesn't run it.

The package installs a small info app (which is just these instructions) plus
the agent itself. It's ~9 MB packaged, ~23 MB installed — nearly all of that is
the Tailscale binary.

### Option B: novacom install script (for development)

With the device connected over novacom:

```sh
cd agent-tailscale
make                      # build the ~21 KB agent plugin
./install-tailscale-agent.sh
```

See [`agent-tailscale/BUILD.md`](agent-tailscale/BUILD.md) for the toolchain and
for how to build the Tailscale binary itself.

---

## Part 2 — Create the profile on the device

**Settings → VPN → Add Profile**

| Field | What to enter |
|---|---|
| **Connection Type** | Tailscale |
| **VPN Server** | anything, e.g. `tailscale` |
| **Auth key** | leave blank to sign in with the QR code, or paste a `tskey-auth-…` |
| **Device name** | defaults to the TouchPad's hostname; this is how it appears in your tailnet |
| **Login server** | blank for Tailscale; your server's URL for Headscale |
| **Exit node** | blank for a split tunnel (see below) |
| **Accept subnet routes** | leave ticked |
| **Use Tailscale DNS** | leave ticked |

Then **Save & Connect**, and approve the device with the QR code or link.

### About that "VPN Server" box

webOS insists on a hostname or IP before it will let you continue, but Tailscale
has no such concept — it finds its own servers. **Whatever you type is ignored**;
it's only the label you'll see in the profile list. The agent can't pre-fill it,
because the stock Add-Profile screen populates that field before it has even
loaded the list of agents.

Headscale users: put your server's URL in the **Login server** field on the next
screen — that's the one the agent actually reads.

### Split tunnel vs. exit node

- **Exit node blank** (default): only traffic to your tailnet goes through the
  tunnel. Everything else uses the local network directly. This is the normal
  Tailscale behaviour and what you usually want.
- **Exit node set** to a peer's name or `100.x` address: *all* traffic is routed
  through that peer, like a traditional VPN. Useful on untrusted Wi-Fi.

---

## Verifying & troubleshooting

Once connected, the device appears in your admin console with a `100.x` address,
and you can reach other tailnet machines by name.

**Log on the device:** `/var/log/webos-tailscale-agent.log` — it carries both the
agent's lines and the connection script's.

| Symptom | Cause / fix |
|---|---|
| "Sign-in timed out" | The code wasn't approved within 10 minutes. Connect again for a new one. |
| "No answer from Tailscale" | The TouchPad couldn't reach the login server. Check the Wi-Fi, including any hotel sign-in page. |
| A QR code appears even though you set an auth key | The key was refused: expired, already used, or mistyped. Use the code, or generate a new key. |
| Connects, but private hostnames don't resolve | Tick **Use Tailscale DNS**. That points the device's resolver at Tailscale, so lookups follow the tunnel. |
| Connects, but can't reach a LAN behind a subnet router | Tick **Accept subnet routes**, and make sure the route is approved in the admin console. |
| Exit node selected and everything stops working | Reverse-path filtering. The agent sets it to loose mode automatically; if you've hardened `rp_filter` yourself, that's the culprit. |
| No Tailscale option in Settings → VPN | The `.ipk` was installed without running `postinst` (i.e. with `palm-install`). Reinstall via Preware. |
| Device shows the old name in your tailnet | The name is stored in the profile. Edit the profile and change **Device name**. |

---

## Uninstalling

Disconnect first, then remove the app with **Preware** or **WebOS Quick Install**.
The launcher offers no Delete button for it on purpose: deleting from there skips
the clean-up step and leaves a broken Tailscale entry in Settings → VPN. Afterwards,
remove the device from your Tailscale admin console.

---

## Known limitations

- **No auto-connect at boot.** Reconnect from Settings → VPN after a restart.
- **IPv6 is not available.** webOS 3.0.5's kernel has no IPv6 stack, so the
  tunnel is IPv4-only. Tailscale detects this and carries on.
- **Reinstalling the app resets the node's identity**, since its state lives in
  the app directory. You'll need to authenticate again, and a stale entry will be
  left in your admin console to delete.
- **Tested on the HP TouchPad (webOS 3.0.5) only.** Other webOS devices have a
  different VPN app and are untested.

---

## How it performs

Better than you would expect from 2011 hardware, because WireGuard is cheap:

- **ChaCha20-Poly1305: ~146 Mbit/s** on a single core — far above what the
  device's Wi-Fi can carry, so encryption is never the bottleneck.
- **Exit-node overhead ~17%** on a real download (a 10 MB file took 19.5 s
  direct, 23.6 s through an exit node on the other side of the country).
- **Memory: 45–75 MB.**
- **NAT traversal works.** Connections to peers on the same LAN are direct in a
  few milliseconds; connections across the internet start on a relay and then
  upgrade to a direct path, exactly as Tailscale does everywhere else.

---

## How it works (for the curious)

webOS has a **pluggable VPN agent** model: `PmVpnDaemon` scans
`/usr/lib/vpn/agents/*/` for a `vpn-plugin-info.json` manifest and `dlopen`s the
plugin it names. The agent declares its own form fields, and the stock VPN app
renders whatever it's given. So a new protocol needs **no patch** to either the
daemon or the app — the same mechanism the OpenVPN agent uses.

The Tailscale agent is a ~21 KB C plugin that spawns one child process, a shell
script owning `tailscaled` plus `tailscale up`, and translates that script's
output into the connection states the UI displays.

The interesting part is that **Tailscale runs at all**. It's written in Go, and
Go officially requires a Linux kernel of 3.2 or newer — the TouchPad runs
2.6.35. That floor turns out to be policy rather than a hard requirement: a
static Go binary (`CGO_ENABLED=0`) runs fine, and because it's static it also
sidesteps the device's 2008-era glibc and its unusable OpenSSL 0.9.8k, carrying
its own TLS 1.3 instead. That's why this agent needs no supporting packages
while the OpenVPN one does.

Full technical notes, including the several ways this can go wrong on a kernel
this old, are in [`agent-tailscale/BUILD.md`](agent-tailscale/BUILD.md).
