# Starlink Bypass Mode + Your Own Router and Mesh Wi-Fi

### A step-by-step guide for normal people

This guide shows exactly how I replaced the Starlink router with my own router (a **UniFi Security Gateway**) and my own **mesh Wi-Fi** (Mercusys), using Starlink's **Bypass Mode**. It explains every step: what to click, what to plug in, and how to tell it worked.

> ✅ **Result:** Xbox NAT type went from problems to **Open (All services available)**, and EA FC Squad Battles works again.

You don't need to be a network expert. Do the steps in order, and check the "✅ How to know it worked" box after each chapter before moving on.

![After: one router, mesh Wi-Fi](images/02-after.svg)

---

## Contents

0. [Why I did this](#0-why-i-did-this)
1. [What you need](#1-what-you-need)
2. [Words you will see (mini dictionary)](#2-words-you-will-see-mini-dictionary)
3. [Install the UniFi controller (UniFi OS Server) on a PC](#3-install-the-unifi-controller-unifi-os-server-on-a-pc)
4. [Prepare the network settings before you swap](#4-prepare-the-network-settings-before-you-swap)
5. [Factory reset and adopt the USG](#5-factory-reset-and-adopt-the-usg)
6. [Internet, DNS and IPv6 settings on the USG](#6-internet-dns-and-ipv6-settings-on-the-usg)
7. [Turn on UPnP (for the Xbox) and the bug workaround](#7-turn-on-upnp-for-the-xbox-and-the-bug-workaround)
8. [Swap day: Bypass Mode, cables and mesh](#8-swap-day-bypass-mode-cables-and-mesh)
9. [Check that everything works](#9-check-that-everything-works)
10. [Troubleshooting (every problem I actually hit)](#10-troubleshooting-every-problem-i-actually-hit)
11. [What Bypass Mode does NOT fix](#11-what-bypass-mode-does-not-fix)

---

## 0. Why I did this

I had two problems.

### Problem 1: the Xbox could not reach EA's servers (CGNAT + double NAT)

In **EA FC**, *Squad Battles* would not start on my Xbox, even though you play against the computer. It still has to talk to EA's servers, and the Xbox had **NAT problems**.

The reason: there were **two layers of NAT** between my Xbox and the internet.

![Before: two layers of NAT](images/01-before.svg)

1. **Starlink's own NAT, called CGNAT.** Starlink doesn't give you your own public IPv4 address. You share one with many other customers. Your Starlink "public" address looks like `100.x.x.x`, and any address from `100.64.0.0` to `100.127.255.255` means **you are behind CGNAT**.
2. **The Starlink router's NAT** on top of that.

![What is CGNAT](images/03-cgnat.svg)

I can't remove layer 1; only Starlink can (see [chapter 11](#11-what-bypass-mode-does-not-fix)). But I **can** remove layer 2 and replace it with a router that does what games need:

- **UPnP**: the Xbox can open the ports it needs by itself.
- **IPv6**: Starlink gives you *real* IPv6 addresses with no CGNAT, and Xbox Live uses IPv6 when it can.

### Problem 2: the Starlink Wi-Fi (Gen 1) was horrible to manage

The built-in Starlink Wi-Fi has almost no settings: no proper client list, no fixed addresses, no UPnP control, and poor coverage in my house. I wanted a mesh system for coverage and a "real" router for control.

### The solution in one sentence

> Put Starlink in **Bypass Mode** (it becomes a plain modem), let a **UniFi USG** be the only router, and let the **mesh Wi-Fi run in Access Point mode** (Wi-Fi only, no routing).

---

## 1. What you need

| Thing | What I used | Notes |
|---|---|---|
| Starlink | Starlink **Mini** | Must support Bypass Mode and have an Ethernet port (the Mini has one). Other Starlink kits may need the Starlink Ethernet Adapter. |
| Router | **UniFi Security Gateway (USG 3P)** | Old but works. Any router works with this guide's idea; the UniFi parts are USG-specific. |
| Mesh Wi-Fi | **Mercusys** mesh, 3 boxes | Any mesh system with **Access Point mode** works. |
| A PC that is on most of the time | Linux PC with **Docker** | Runs the UniFi controller software that manages the USG. |
| 2–3 network cables | normal Ethernet cables | Starlink → USG, USG → mesh box, mesh box → PC |
| ~15 minutes of downtime | | Internet is off while you swap. |

> 💡 **Do you need a network switch?** No, not with this setup. I first planned to put a MikroTik switch between the USG and the mesh, but with only one cable leaving the USG, a switch is one box too many.

---

## 2. Words you will see (mini dictionary)

| Word | Plain meaning |
|---|---|
| **Router** | The box that hands out addresses at home and connects your home to the internet. You should have **one**. |
| **NAT** | How a router lets many devices share one internet address. One NAT is normal. Two is "double NAT" and games hate it. |
| **CGNAT** | Starlink's own NAT. Thousands of customers share one public IPv4 address. |
| **Bypass Mode** | A Starlink setting: the Starlink router stops being a router and Wi-Fi and just passes the internet through its cable. |
| **WAN port** | The router's "internet in" port. |
| **LAN port** | The router's "home network out" port. |
| **DHCP** | Automatic handing-out of addresses (`192.168.1.x`). |
| **Access Point (AP) mode** | The mesh only does Wi-Fi. The USG does all the thinking. |
| **UPnP** | Lets the Xbox ask the router to open ports for it. Needed for Open/Moderate NAT. |
| **Adopt** | "Pair" a UniFi device with the UniFi controller software. |
| **Inform address** | The address the USG uses to phone home to the controller, e.g. `http://192.168.1.6:8080/inform`. |

---

## 3. Install the UniFi controller (UniFi OS Server) on a PC

The USG has no app or web page for its settings. You manage it with Ubiquiti's controller software. I ran **UniFi OS Server in Docker** on my Linux PC.

### 3.1 Give the PC a fixed address (very important)

The USG will "phone home" to the PC at a **fixed address**. I used **`192.168.1.6`**. Later (chapter 4.3) we tell the USG to always give the PC that address. Use the PC's **wired** network port, because the reservation is tied to that port's MAC address.

### 3.2 Docker Compose file

Copy [`files/docker-compose.yaml`](files/docker-compose.yaml) into a folder, for example `~/unifi-os-server/`. Two things to check before starting:

1. **`UOS_SYSTEM_IP`** must be the PC's fixed address (`192.168.1.6`).
2. **The data folders** must point to real folders. I used `./data`, `./persistent` and so on, which means "next to the compose file".

> ⚠️ **Mistake I made:** the example compose file I started from had `UOS_SYSTEM_IP=unifi.example.com` and folders like `/path/to/unifi-os-server/...`. I started it without changing them, so the data went to a nonsense folder and devices could never find the server. **Fill in your real values first.**

Start it:

```bash
cd ~/unifi-os-server
docker compose up -d
```

Wait 1–2 minutes, then open **https://localhost:11443** in your browser. You'll get a certificate warning; that's normal for a home server, so click "continue". Create your admin account.

### 3.3 Lock the version (USG owners MUST do this)

**UniFi Network 10.6 is the last version that can manage the old USG.** Newer versions drop it completely. So I **pinned** the Docker image to the exact version I installed, not `:latest`:

```yaml
image: ghcr.io/lemker/unifi-os-server@sha256:c0136d42...  # pinned: Network 10.6 = last version with USG support
```

To find your own exact version:

```bash
docker image inspect ghcr.io/lemker/unifi-os-server:latest -f '{{index .RepoDigests 0}}'
```

Also turn **off automatic application updates** in the UniFi OS settings, so the Network app can't update itself past 10.6.

### 3.4 Make Docker start when the PC boots

On my PC, Docker only started when something used it, so after a reboot the UniFi server stayed off. Fix it once:

```bash
sudo systemctl enable docker
```

> The internet keeps working when the UniFi server is off. The USG routes on its own. You only lose the ability to change settings.

#### ✅ How to know it worked
- https://localhost:11443 shows the UniFi login.
- The **Network** app opens, and its version (Settings → System) shows **10.6.x**.

---

## 4. Prepare the network settings before you swap

Set these in the **Network** app before the USG is even connected. That way, the USG gets everything right the first time.

### 4.1 Your home network (LAN)

Settings → Networks → **Default**:

| Setting | Value | Why |
|---|---|---|
| Gateway/Subnet | `192.168.1.1/24` | Same range Starlink used, so nothing feels different |
| DHCP range | `192.168.1.20` – `192.168.1.254` | Keeps `.2`–`.19` free for devices with fixed addresses |
| DNS servers | `1.1.1.2` and `1.0.0.2` | Cloudflare DNS with malware blocking |

### 4.2 IPv6

UniFi **refuses** IPv6 settings until a gateway (the USG) has been adopted. Do this in chapter 6.

### 4.3 Reserve the PC's address

Client Devices → your PC → Settings → **Fixed IP address** → `192.168.1.6`.

#### ✅ How to know it worked
- The Default network shows the DHCP range `.20`–`.254`.
- Your PC appears in the client list with a fixed IP of `192.168.1.6`.

---

## 5. Factory reset and adopt the USG

1. **Factory reset the USG**: with it powered on, hold the reset button for about 10 seconds until the lights flash, then let it reboot.
2. A freshly reset USG uses `192.168.1.1` with the login `ubnt` / `ubnt`.
3. Connect your PC to the USG's **LAN 1** port. The PC may not get `192.168.1.6` yet, because the USG doesn't know your settings yet. Check the PC's address.
4. Tell the USG where the controller is. Open a terminal:

   ```bash
   ssh ubnt@192.168.1.1        # password: ubnt
   set-inform http://192.168.1.6:8080/inform
   ```

   If your PC currently has a different address, put that address in the URL instead.
5. In the UniFi **Network** app, the USG appears under **UniFi Devices** with an **Adopt** button. Click it.
6. Wait. The state goes *Adopting → Provisioning → Online*. The first time this takes a few minutes.

> 🔑 After adoption the USG **no longer** accepts `ubnt`/`ubnt`. The new SSH login is under Settings → System → Advanced → **Device Authentication**.

#### ✅ How to know it worked
- The USG shows **Online** in UniFi Devices.

---

## 6. Internet, DNS and IPv6 settings on the USG

Settings → Internet → **Internet 1** (the WAN):

| Setting | Value |
|---|---|
| Connection type (IPv4) | **DHCP**: Starlink in bypass hands the USG its address |
| DNS (IPv4) | manual: `1.1.1.2`, `1.0.0.2` |
| IPv6 connection type | **DHCPv6** |
| Prefix delegation size | **56** (Starlink hands out a /56) |
| DNS (IPv6) | manual: `2606:4700:4700::1112`, `2606:4700:4700::1002` |

Then Settings → Networks → **Default** → IPv6:

| Setting | Value |
|---|---|
| IPv6 interface type | **Prefix Delegation** |
| Prefix delegation interface | **WAN / Internet 1** |
| Router Advertisement (RA) | **On** |
| DHCPv6 DNS | `2606:4700:4700::1112`, `2606:4700:4700::1002` |

> These are Cloudflare's "malware blocking" DNS servers. You can use your own.

#### ✅ How to know it worked
You can only fully check this on swap day (chapter 9). Before that, the settings simply save without errors.

---

## 7. Turn on UPnP (for the Xbox) and the bug workaround

### 7.1 The normal way

Settings → Internet / Gateway → **UPnP**: turn it on, with **Secure mode** and **NAT-PMP** on.

### 7.2 The bug I hit

On my setup (Network 10.6 + USG) the setting saved, but **the USG never got it**. The controller's log said:

```
ERROR ugw - Not enabling UPnP because LAN interface is missing.
```

### 7.3 The workaround: `config.gateway.json`

The USG reads an extra settings file from the controller every time it gets its configuration. I put UPnP there.

1. The file goes in the **site folder** of the controller. In my Docker setup that's `/var/lib/unifi/sites/default/` inside the container, which is `./var-lib-unifi/sites/default/` next to the compose file.
2. Create the file with the contents of [`files/config.gateway.json`](files/config.gateway.json):

   ```json
   {
     "service": {
       "upnp2": {
         "listen-on": ["eth1"],
         "nat-pmp": "enable",
         "secure-mode": "enable",
         "wan": "eth0"
       }
     }
   }
   ```

   `eth0` is the USG's **WAN 1** port and `eth1` is **LAN 1**.

   Easiest way, from the folder with your compose file:

   ```bash
   docker exec -u unifi unifi-os-server mkdir -p /var/lib/unifi/sites/default
   docker cp files/config.gateway.json unifi-os-server:/var/lib/unifi/sites/default/config.gateway.json
   ```

3. In UniFi: UniFi Devices → USG → Settings (⚙) → **Force provision** (sometimes under "Manage" or "Device settings").

#### ✅ How to know it worked
SSH into the USG with the Device Authentication login and run:

```bash
sudo netstat -lnup | grep miniupnpd
```

You should see `miniupnpd` listening on port **1900** and **5351**.

> ⚠️ A broken `config.gateway.json` can make the USG stuck in "provisioning". Check the JSON (for example at a JSON validator) before you save it.

---

## 8. Swap day: Bypass Mode, cables and mesh

![Swap order](images/05-swap-order.svg)

### 8.1 Turn on Bypass Mode

In the **Starlink app**: **Settings → Router → Bypass Mode** → on, then confirm.

- The Starlink Wi-Fi **disappears**. Do this while your phone still has the Starlink Wi-Fi, because after this you're offline until the USG is connected.
- **Undoing** Bypass Mode usually means a **factory reset of the Starlink router**. Read the warning in the app.

> ❌ **Don't "test" the USG behind the Starlink router first (without bypass).** The Starlink router gives the USG a `192.168.1.x` address, and the USG's own home network is also `192.168.1.x`. A router can't have the same network on both sides, so it breaks in confusing ways. Turn bypass on first.

### 8.2 Plug in the cables

![USG ports](images/04-usg-ports.svg)

1. **Starlink Ethernet port → USG `WAN 1`**
2. **USG `LAN 1` → main mesh box** (the one that will be "box 1")
3. Mesh box 2 and 3: **power only**, placed around the house. They connect wirelessly.
4. **Mesh box 2 → cable → your PC** (my PC is next to box 2).
5. Power on the USG and wait **2–3 minutes**.

### 8.3 Put the mesh in Access Point mode (DON'T SKIP)

![Router mode vs AP mode](images/06-mesh-mode.svg)

Out of the box, most mesh systems act as **routers**. That gives you double NAT all over again, which is exactly what we're trying to remove.

In the **Mercusys** app (menu names can differ a bit between versions):
**More → Advanced → Operation Mode → Access Point** → save. The boxes restart, which takes 1–2 minutes.

- Keep the **same Wi-Fi name and password**, so phones and the Xbox reconnect by themselves.
- Settings like DHCP, IPv6, QoS, parental controls and port forwarding disappear or turn grey. **That's correct**: the USG does all that now.

> 🕵️ **How I noticed the mesh was in router mode:** my PC suddenly had the address **`192.168.68.55`**. `192.168.68.x` is the mesh system's own network. The UniFi controller also lost contact with the USG, because the USG was still looking for `192.168.1.6`. After switching to AP mode, the PC got `192.168.1.6` again.

### 8.4 Re-plug the PC

Unplug the PC's network cable and plug it back in. It should get **`192.168.1.6`**.

---

## 9. Check that everything works

Go through this list. Every line should be ✔.

| Check | How | Good result |
|---|---|---|
| PC has the right address | Linux: `ip -4 addr` · Windows: `ipconfig` | `192.168.1.6` (others: `192.168.1.x`) |
| Internet works | open any web page | loads |
| USG online in UniFi | UniFi Devices | **Online** |
| USG has a Starlink address | UniFi device page, or on the USG: `ip addr show eth0` | `100.x.x.x` (that's CGNAT, and it's expected) |
| IPv6 works | https://test-ipv6.com | 10/10, or close to it |
| UPnP is running | chapter 7 check | `miniupnpd` on 1900/5351 |
| Starlink app / dish still reachable | Starlink app on home Wi-Fi, or open http://192.168.100.1 | dish stats show |
| **Xbox NAT** | Xbox: **Settings → General → Network settings → Test NAT type** | **Open** or **Moderate** (I got **Open: All services available**) |

> 💡 The Starlink dish is still reachable at **`192.168.100.1`** (also `dishy.starlink.com`) in bypass mode. The USG sends that traffic out through the Starlink connection, so the Starlink app and browser extensions for dish stats keep working. **Per-device usage** no longer shows in Starlink, because the Starlink router isn't routing anymore. Use the client list in UniFi instead.

---

## 10. Troubleshooting (every problem I actually hit)

| Symptom | Cause | Fix |
|---|---|---|
| UniFi web page never loads, container is "Up" | Docker couldn't open port **8080** (something else was using it), so the container started **without networking** | Free the port, then `docker compose up -d --force-recreate` |
| Devices can never find the controller | Compose file still had example values (`unifi.example.com`, `/path/to/...`) | Fill in real values (chapter 3.2) and recreate |
| UniFi server is off after a reboot | `docker.service` wasn't enabled (only socket-activated) | `sudo systemctl enable docker` |
| UPnP setting saved but not on the USG | Controller bug: *"Not enabling UPnP because LAN interface is missing"* | `config.gateway.json` workaround (chapter 7.3) |
| USG clock says the wrong date (months off) | USG has no internet yet, so no time sync | Fixes itself once the WAN is connected |
| USG "disconnected" in UniFi, but internet works | PC lost `192.168.1.6`, often because the mesh is in **router mode** (PC shows `192.168.68.x`) | Mesh → **Access Point mode**, re-plug the PC |
| PC loses a manually added IP after ~45 s (Linux) | NetworkManager gives up on DHCP and restarts the connection, wiping extra addresses | Make a separate temporary static connection with `nmcli con add ...` |
| `ssh ubnt@192.168.1.1` → *Permission denied* | After adoption the login changes | Use Settings → System → Advanced → **Device Authentication** |
| Xbox still **Strict** | Double NAT still exists somewhere, or UPnP isn't running | Check: mesh in AP mode? `miniupnpd` running? Restart the Xbox. See chapter 11. |

---

## 11. What Bypass Mode does NOT fix

Be honest with yourself here: **bypass mode does not give you a public IPv4 address.** Starlink's CGNAT (layer 1 in the picture at the top) is still there. Your USG still gets a `100.x.x.x` address.

What you **do** get:

- ✔ No more double NAT inside your home: my Xbox shows **NAT type Open** even though Starlink's CGNAT is still there
- ✔ EA FC Squad Battles works again
- ✔ UPnP the Xbox can use
- ✔ Real, public **IPv6** for every device
- ✔ Full control: client list, fixed addresses, DNS, traffic per device
- ✔ Proper mesh Wi-Fi coverage

If you need *incoming* IPv4 (hosting a game server, reaching a camera from outside):

- Starlink offers a **public IPv4** option on some business plans.
- Or use a tunnel: **Tailscale**, **Cloudflare Tunnel**, or a cheap VPS with WireGuard.
- Or use **IPv6**, which works without any of this, if the other side supports it.

---

### Final setup

```
Starlink Mini (Bypass Mode)
   │  cable
   ▼
USG  WAN 1 ── (only router: DHCP, UPnP, IPv6, firewall) ── LAN 1
                                                            │ cable
                                                            ▼
                                              Mesh box 1 (Access Point mode)
                                               ╱ wireless              ╲ wireless
                                      Mesh box 2                    Mesh box 3
                                          │ cable
                                          ▼
                              PC 192.168.1.6 (UniFi OS Server in Docker)
```

*Written December 2026. UniFi Network 10.6, USG firmware 4.4.57, Starlink Mini. Menus change over time; if a button has moved, look for the same words nearby.*
