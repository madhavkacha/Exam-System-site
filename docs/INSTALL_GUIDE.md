# Offline Exam System — Installation Guide

This guide walks you through setting up the exam system on a fresh Ubuntu
Server VM, step by step, in plain language. If you've never done this
before, follow it exactly in order.

---

## What you need before you start

1. A Windows/Mac/Linux PC with **MobaXterm** (or any SSH+SFTP client)
   installed.
2. A VirtualBox VM running **Ubuntu Server 26.04 LTS**, already turned on,
   with:
   - Network set to **Bridged Adapter** (not NAT) — this is what lets
     other PCs on your lab network actually reach it.
   - SSH access working (you can already log into it from MobaXterm).
3. The exam system's `exam-system.zip` file, saved somewhere on your PC.
4. Your lab's network range (called a "subnet"), e.g. `<your-LAN-subnet>`. If
   you don't know it, run this on the VM once you're logged in:
   ```
   ip a
   ```
   Look for a line like `inet <VM-IP>/24` — the first three numbers
   (`<net-prefix>`) plus `.0/24` at the end is your subnet:
   `<your-LAN-subnet>`.

---

## Step 1 — Copy the zip file onto the VM

1. Open MobaXterm and connect to your VM over SSH (same as always).
2. In the **left-hand file panel** (this is SFTP — a simple drag-and-drop
   file transfer), drag `exam-system.zip` from your PC into the VM's home
   folder.
3. Back in the terminal, confirm it actually arrived:
   ```
   ls -la ~/exam-system.zip
   ```
   You should see a real file size, not an error.

---

## Step 2 — Unzip it

```bash
cd ~
unzip -o exam-system.zip
cd exam-system
```

---

## Step 3 — Run the setup script

**First time ever on this VM**, pass your subnet as shown:

```bash
sudo bash deploy/setup.sh <your-LAN-subnet>
```

(Replace `<your-LAN-subnet>` with your own subnet from the "before you start"
section above.)

You'll be asked for your sudo password once. After that, **just watch — no
more input needed.** You'll see a progress bar update as it goes:

```
[########------------] 40%  |  Step 7/17  |  Elapsed: 42s  |  Est. remaining: ~118s
>>> Creating database and application role
```

This takes a few minutes — most of the time is just downloading packages,
which depends on your internet speed. When it's done, you'll see a box
like this:

```
============================================================
 INSTALL COMPLETE — verified working end-to-end
============================================================

  Student login:   http://<your-VM-IP>/
  Staff login:      http://<your-VM-IP>/staff-login.html

  Admin username:  admin
  Admin password:  <generated-password>

  (Change this password from Admin -> Account once logged in.)
============================================================
```

**Write down (or screenshot) that admin password right now.** It's only
shown this one time.

The line that says **"verified working end-to-end"** means the script
itself tested logging in before telling you it succeeded — so if you see
that line, you're genuinely done, not just hoping it worked.

---

## Step 4 — Log in and confirm it works

1. On any PC on the same lab network, open a browser and go to the
   **Staff login** URL shown above (`http://<your-VM-IP>/staff-login.html`).
2. Log in with `admin` and the password from Step 3.
3. You should land on the Admin Console.

If that works, you're fully set up. The setup script has already imported the
master workbook (students + subjects) and created a login for every student
who did not have one (password = Application Id). Go to **Students** to search
the full roster (Course code — options show the name — and Semester dropdowns), add a student,
or control that course + semester's logins, or open **Question Sets** to upload
a subject paper — choose course → semester → subject code (the dropdown shows
`code name`) and check the "Students who will receive this paper" list before
uploading (Admin always; faculty need the `upload_questions` grant). See
README.md for question sets, exams, and the rest of the flow.

---

## Pushing an update later

Whenever you get a new `exam-system.zip` with fixes or new features:

```bash
cd ~
unzip -o exam-system.zip
cd exam-system
sudo bash deploy/setup.sh
```

**No subnet argument this time** — the script automatically detects this
VM was already set up once, and switches to a much faster "update mode"
that just syncs the changed files and restarts, without touching your
database, firewall, or Postgres configuration.

You'll see a shorter progress bar (5 steps instead of 17), and at the end:

```
============================================================
 UPDATE COMPLETE — verified the running server matches disk
============================================================
```

Same principle: it doesn't just say "done," it actually checks that the
running server is serving the new files before claiming success.

---

## If something goes wrong

### The script stops with an error partway through

Read the last few lines above the error — they usually say exactly what
failed (e.g. a package that couldn't download). Fix that specific issue
(often just a flaky internet connection — try running the same command
again) and re-run `sudo bash deploy/setup.sh` — it's safe to run again
from the start.

### "UPDATE FAILED VERIFICATION" after pushing an update

The script is telling you a leftover process is still running and
answering with old code. Run:
```bash
check which process is holding the app's local port
```
This lists whatever's actually using that port. If you see more than one
process, or the update still doesn't take after re-running setup.sh, ask
for help with that exact output.

### You forgot the admin password

You can't recover it, but you can reset it directly in the database.
Read `EXAM_DB_PASSWORD` from the root-only environment file created during
installation (this requires administrator access to the VM), then:
```bash
<app-dir>/venv/bin/python -c \
  "from app.auth import hash_password; print(hash_password('yournewpassword','admin'))"
```
Copy the printed hash (starts with `$2b$12$...`), then:
```bash
sudo -u postgres psql -d <app-database> << 'SQL'
UPDATE users SET password_hash = 'PASTE_HASH_HERE' WHERE username = 'admin';
SQL
```
(Replace `PASTE_HASH_HERE` with what was printed — keep the surrounding
single quotes in that command exactly as shown.)

### Students get instantly auto-submitted with a blank/flashing screen ("Test submitted, score 0")

**Root cause:** this is almost always laptop hibernate, not a bug in the
exam software itself. When your host laptop hibernates, VirtualBox pauses
the VM completely — its internal clock simply stops advancing for however
long the laptop was asleep. When you resume, the VM's clock can be hours
behind real time until something corrects it. If a student starts an exam
during that window, the server computes their exam's end time using its
own (wrong) clock — but the student's own PC has a correctly-synced clock.
The instant the exam page loads, the browser compares real time against
that badly-miscalculated end time, sees it's already "expired," and
auto-submits before a single question even renders.

`setup.sh` configures automatic correction for this, but it depends on
chrony's normal polling cycle to notice a large drift — not always fast
enough to protect a student who starts an exam in that exact window right
after a resume.

**The permanent fix** (already included automatically if you're running a
recent `setup.sh` — re-run it if you're not sure) is a background timer
that force-corrects the clock every 60 seconds, no matter what caused the
drift:

```bash
sudo chronyc makestep
```
```bash
sudo tee /etc/systemd/system/chrony-forcestep.service > /dev/null << 'EOF'
[Unit]
Description=Force an immediate chrony clock correction

[Service]
Type=oneshot
ExecStart=/usr/bin/chronyc makestep
EOF
```
```bash
sudo tee /etc/systemd/system/chrony-forcestep.timer > /dev/null << 'EOF'
[Unit]
Description=Run chrony-forcestep every 60 seconds

[Timer]
OnBootSec=10
OnUnitActiveSec=60

[Install]
WantedBy=timers.target
EOF
```
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now chrony-forcestep.timer
```

Verify it's working:
```bash
sleep 90 && chronyc tracking
```
`System time` should read a small fraction of a second, not thousands.

**Before exam day, as a habit:** after resuming your laptop from hibernate,
give the VM 60-90 seconds before starting any exams, so this timer has a
chance to run at least once.

### The clock/exam timer seems wrong in general

Check with:
```bash
date
```
If it's wrong, force a correction immediately:
```bash
sudo chronyc makestep
```

### Nothing above fixes it

Gather this and ask for help:
```bash
sudo systemctl status exam-system
sudo journalctl -u exam-system -n 50 --no-pager
```

---

## Network Setup for VirtualBox VMs (Prevents Connection Drops)

If you experience network fluctuations, "Connection Failed" popups, or ping
drops on your exam server VM, follow this section. The most common causes
are DHCP timeouts and conflicting netplan configurations.

### Step 1 — Check your current network state

```bash
# View interface names and status
ip -br link

# View current IP addresses
ip -br a

# View routing table
ip r

# Check what netplan files exist
ls -l /etc/netplan
sudo grep -H "" /etc/netplan/*.yaml
```

### Step 2 — Identify the problem

Common symptoms and their causes:

| Symptom | Likely Cause |
|---------|--------------|
| "Activation of network connection failed" popup | DHCP timeout (no DHCP server responding) |
| `Conflicting default route declarations` error | Multiple netplan files with gateway definitions |
| `gateway4 has been deprecated` warning | Old netplan syntax needs updating |
| Interface shows "disconnected" or "30 (disconnected)" | Netplan failed to apply, interface is down |

### Step 3 — Create a clean static IP configuration

**Back up and remove old netplan files:**
```bash
sudo mkdir -p /root/netplan-disabled
sudo mv /etc/netplan/*.yaml /root/netplan-disabled/
```

**Create a single clean configuration file:**

**Option A: Isolated LAN (No Internet Required) — RECOMMENDED for exam servers**

This prevents the server from trying to reach external networks, eliminating
ping drops and network fluctuations common in isolated exam LANs:

```bash
sudo tee /etc/netplan/01-exam-static.yaml > /dev/null <<'EOF'
network:
  version: 2
  renderer: NetworkManager
  ethernets:
    enp0s3:
      dhcp4: false
      dhcp6: false
      accept-ra: false
      addresses: [192.168.0.200/24]
      routes:
        - to: default
          via: 192.168.0.200
      nameservers:
        addresses: [8.8.8.8, 8.8.4.4]
EOF
sudo chmod 600 /etc/netplan/01-exam-static.yaml
```

**Important:** Replace `192.168.0.200` with YOUR server's actual IP address,
and `enp0s3` with your interface name (check with `ip -br link`).

**Option B: Server needs internet access (has a real gateway/router)**

```bash
sudo tee /etc/netplan/01-exam-static.yaml > /dev/null <<'EOF'
network:
  version: 2
  renderer: NetworkManager
  ethernets:
    enp0s3:
      dhcp4: false
      dhcp6: false
      accept-ra: false
      addresses: [192.168.0.200/24]
      routes:
        - to: default
          via: 192.168.0.1
      nameservers:
        addresses: [192.168.0.1, 8.8.8.8]
EOF
sudo chmod 600 /etc/netplan/01-exam-static.yaml
```

Replace `192.168.0.1` with your actual router/gateway IP.

### Step 4 — Validate and apply

```bash
# Validate - should print NOTHING if correct
sudo netplan generate

# Apply the configuration
sudo netplan apply

# Reload NetworkManager connections
sudo nmcli con reload
```

### Step 5 — Verify the configuration

```bash
# Check interface state (should show "100 (connected)")
nmcli -f GENERAL.STATE,IP4.ADDRESS,IP4.GATEWAY dev show enp0s3

# Verify IP assignment
ip -br a

# Check routing table
ip r

# Test connectivity to a client PC
ping -c 4 192.168.0.100
```

### Step 6 — Test stability from a client PC

On a Windows PC on the same network, run a continuous ping for 3-5 minutes:
```cmd
ping 192.168.0.200 -t
```

The "Connection failed" popup should no longer appear because there's no
DHCP wait left to time out.

### Checking for IP conflicts

Before assigning a static IP, verify it's not already in use:

```bash
sudo apt install -y iputils-arping
sudo arping -D -I enp0s3 -c 3 192.168.0.200
```

If another device replies, that IP is already taken — choose a different one.

### VirtualBox Network Settings (on the host PC)

1. **Shut down the VM** before changing network settings
2. Go to VM Settings → Network → Adapter 1:
   - **Attached to:** Bridged Adapter
   - **Name:** Select your physical network adapter (not Wi-Fi/VPN/Hyper-V)
   - **Advanced → Adapter Type:** Intel PRO/1000 MT Desktop
   - **Promiscuous Mode:** Allow All
   - **Cable Connected:** ✓ Checked
3. Start the VM

### If network still fails: Diagnostic commands

Collect this information for troubleshooting:

**On the VM:**
```bash
ip -br a
ip r
ip neigh
sudo journalctl -u NetworkManager --since "5 min ago" --no-pager | tail -40
```

**On the Windows host:**
```cmd
ipconfig /all
arp -a
```

### Fallback: Use NAT with Port Forwarding

If your network won't accept the VM's MAC address (common with port security
or MAC filtering on managed switches), switch to NAT mode:

1. Change VM network from "Bridged Adapter" to "NAT"
2. Add port forwarding: Host Port 8080 → Guest Port 80
3. Clients connect to the Windows host's IP on port 8080

This avoids the extra MAC address entirely, though clients connect via the
host instead of directly to the VM.
