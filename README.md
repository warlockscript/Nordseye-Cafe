# Nordseye Cyber Cafe Manager

Run your internet cafe from one screen. Nordseye locks every customer PC
until a session is started, times and bills it, sells your snacks and
prints, and tells you at the end of the day what you earned.

![Terminals: every PC at a glance](screenshots/counter-terminals.webp)

**[⬇ Download Nordseye 1.1.5](https://nordseye.alphabellsystems.com/#download)** &nbsp;·&nbsp;
**[Website](https://nordseye.alphabellsystems.com/)**

---

## What it does

**For the counter**
- **Every PC at a glance:** who is on, for how long, what they owe, and what they bought.
- **Start a session your way:** open-ended, timed (10 min to hours), as a
  member, or with a printed **ticket code** the customer types in themselves.
- **Billing done for you:** hourly tariffs with free minutes, product sales,
  discounts, tax, and member credit used up automatically.
- **Collect & close** in one step, with change worked out and everything recorded.
- **Message one PC, or all of them.**

**For the customer PC**
- A **lock screen** until a session starts: the counter starts it, or the
  customer types a ticket code or signs in as a member.
- The **time left and the amount owed** stay on screen in a small bar at the top.
- Locks again by itself when time runs out or the session ends, and shows a receipt.
- Pausing locks the PC; the counter resumes it.

**For the owner**
- **Reports:** today's and total revenue, revenue by hour, product sales,
  expenses and net profit.
- **Staff accounts:** admins and cashiers, with cashiers kept away from
  prices, tariffs and settings.
- **Members** with prepaid credit, **products** with stock, **tariffs** by day of the week.

**Built to keep running**
- Works on your **local network only**: no internet needed, no monthly fee, your data stays in the cafe.
- Starts by itself when the PCs are switched on, and recovers by itself if
  something stops or freezes. Running sessions carry on after a restart or power cut.
- Windows and Linux, mixed freely: a Windows server with Linux customer PCs is fine.

### The counter

| | |
|---|---|
| ![Cashing: a bill with a discount, cash received and change](screenshots/counter-cashing.webp) | ![One PC's session: time remaining and amount owed](screenshots/counter-session.webp) |
| ![Reports: revenue by hour, totals, expenses and profit](screenshots/counter-reports.webp) | ![Tickets: prepaid codes printed at the counter](screenshots/counter-tickets.webp) |

### A customer PC

| | |
|---|---|
| ![The lock screen: ticket code or member login](screenshots/pc-lock.webp) | ![The receipt shown when a session ends](screenshots/pc-receipt.webp) |

The session bar, and the panel it opens into:

![Session bar: time left, clock and amount owed](screenshots/pc-bar.png)

![Session panel: amount owed, time remaining, Pause and End Session](screenshots/pc-overlay.png)

<sub>Screenshots show an invented cafe; names and figures are examples.</sub>

---

## What you need

- One **server PC** at the counter, and the **customer PCs**, all on the same
  network (same router or switch).
- **Windows 10/11**, or **Linux**: Ubuntu 22.04+, Debian 12+, Fedora.
- Nothing else: the Windows installer brings everything it needs, and the
  Linux packages pull in what they need.

---

## Install

Download the files for your system from the
**[website's download section](https://nordseye.alphabellsystems.com/#download)**
(each file can be checked against its `SHA256SUMS.txt`).

### 1. The server (counter PC)

| System | File | How |
|---|---|---|
| Windows | `Nordseye-Setup-1.1.5.exe` | Run it and choose **Counter PC** |
| Ubuntu / Debian | `nordseye-server_1.1.5_all.deb` | `sudo apt install ./nordseye-server_1.1.5_all.deb` |
| Fedora | `nordseye-server-1.1.5-1.noarch.rpm` | `sudo dnf install ./nordseye-server-1.1.5-1.noarch.rpm` |

Then open the dashboard: **http://localhost:8766/**. From another device,
use `http://<server IP>:8766/`.

### 2. Each customer PC

| System | File | How |
|---|---|---|
| Windows | `Nordseye-Setup-1.1.5.exe` (the same file) | Run it, choose **Customer PC**, enter the server's IP and a name like `PC 01` |
| Ubuntu / Debian | `nordseye-agent_1.1.5_all.deb` | `sudo apt install ./nordseye-agent_1.1.5_all.deb` then `sudo nordseye-agent-setup --server <server IP> --name "PC 01"` |
| Fedora | `nordseye-agent-1.1.5-1.noarch.rpm` | `sudo dnf install ./nordseye-agent-1.1.5-1.noarch.rpm` then `sudo nordseye-agent-setup --server <server IP> --name "PC 01"` |

Sign out and back in (or reboot). The PC shows the lock screen and appears on
the dashboard.

**Upgrading:** install the new version over the old one. Your data is kept.

**Windows may say "Windows protected your PC"**, because the installer is not
yet code-signed: click **More info → Run anyway**.

---

## First steps

1. **Sign in** with **admin / 1234**.
2. **Make it yours:** Settings → Employees → add your own admin account, sign
   in with it, and **delete `admin`**. Add cashier accounts for your staff.
3. Set your cafe name, currency and tax under **Settings**, and your prices
   under **Tariffs** and **Products**.
4. Click a PC on **Terminals** to start its first session.

## Good to know

- **Give the server PC a fixed IP address** (in your router: "DHCP
  reservation"). If its address changes, the customer PCs can't find it.
- **Windows server:** set the network to **Private** (Settings → Network &
  internet → your connection). On a "Public" network, customer PCs can't connect.
  On Fedora, allow the server through the firewall with
  `sudo firewall-cmd --permanent --add-service=nordseye && sudo firewall-cmd --reload`.
- **Customer PCs:** use a standard (non-admin) Windows/Linux account that
  signs in automatically.
- **Windows server:** Start menu → Nordseye → **Stop / Start Nordseye Server**;
  it also starts by itself at every boot. Your data is kept in
  `C:\ProgramData\Nordseye\Server` (Linux: `/var/lib/nordseye`). Back that
  folder up.

## What changed in 1.1.5

- **The Windows installer finishes cleanly.** With "Open the dashboard" ticked on
  its last page, a reinstall could end in "Internal error: CallSpawnServer"
  instead of opening the browser.

## What changed in 1.1.4

- **One Windows installer**, `Nordseye-Setup.exe`: it asks whether this
  is the counter PC or a customer PC and sets up the rest.
- **Nothing else to install on Windows.** Python is no longer needed.
- Installs over the earlier zip-based version in place; the data is kept.

## What changed in 1.1.3

- **Linux customer PCs:** the pause and timer symbols drew as empty boxes,
  because the usual Linux fonts don't carry them. Fixed.
- **The session bar shows the amount owed.** It was too narrow, so the amount
  only appeared once the customer opened the panel.

---

## Contact

Questions, licensing and support: **Master Pro Sounds and Lights Services**,
[masterpro0115@gmail.com](mailto:masterpro0115@gmail.com)

---

Nordseye is proprietary software. © 2026 Master Pro Sounds and Lights Services. All rights reserved.
