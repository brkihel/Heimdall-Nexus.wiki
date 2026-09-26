# Installation on Windows

This guide takes you from nothing to a running Valheim server, with an admin
panel and a website, on a Windows computer. It is written for people who have
**never set up a server**: each step says what to do, what you will see on
screen and what to do if something looks different.

> [!TIP]
> **Already comfortable with Valheim servers and PowerShell?** Jump to the
> [quick reference for veterans](#quick-reference-for-veterans) at the end.

**At the end you will have:**

- the **Valheim dedicated server** running on your PC, started and stopped with a button;
- the **panel (Jarl)**, a page in your browser to run the server: start, stop, mods, backups, settings;
- the **server's website**, with live status and the mod list, to show your friends.

**How long it takes:** 20 to 40 minutes, mostly waiting for Valheim to download
(about 2 GB).

**Do I need to know how to code?** No. You will copy and paste a few commands.
The rest is clicking.

**The path, in short:**

1. [Install Git](#step-1-install-git)
2. [Open PowerShell as administrator](#step-2-open-powershell-as-administrator)
3. [Download Heimdall Nexus](#step-3-download-heimdall-nexus)
4. [Open the installer](#step-4-open-the-installer)
5. [Fill in the wizard](#step-5-fill-in-the-wizard)
6. [Sign in to the panel and start the server](#step-6-sign-in-to-the-panel-and-start-the-server)
7. [Join the server from Valheim](#step-7-join-the-server-from-valheim)
8. [Let friends join over the internet](#step-8-let-friends-join-over-the-internet)
9. [Get the PC ready to be a server](#step-9-get-the-pc-ready-to-be-a-server)

---

## Before you start

### What you need

| | Minimum | How to check |
|---|---|---|
| Windows | Windows 10 (version 1809 or newer), Windows 11 or Windows Server 2019/2022, **64-bit** | Windows key + R → type `winver` → Enter |
| Memory | 8 GB. The server alone uses 2 to 4 GB | Ctrl + Shift + Esc → **Performance** tab → **Memory** |
| Disk | 10 GB free on drive C: | File Explorer → **This PC** |
| Account | A Windows **administrator** account | If you install programs yourself, you probably have one |
| Internet | To download the game; later, for friends to connect | |

If you will also play on the computer that runs the server, plan for **16 GB**
of memory: the game and the server together go past 8 GB.

### Words used in this guide

- **Dedicated server:** an official Iron Gate program that keeps a Valheim world
  running without anyone playing on it. Players join it like a friend's world.
- **PowerShell:** Windows' command window. It is where you paste this guide's commands.
- **Administrator:** the mode that lets PowerShell install things on Windows.
  Without it, the installation cannot create the services.
- **Git:** a program that downloads Heimdall Nexus from GitHub and later fetches updates.
- **Windows service:** a program that runs in the background, with no window,
  and starts by itself with the computer. The server, the panel and the website become services.
- **IP:** a computer's "address" on the network. At home it looks like
  `192.168.0.25`. On the internet your router has another number, the **public IP**.
- **Port:** a numbered "door" on the computer. Valheim uses ports **2456** and
  **2457**; the website uses **80**.
- **Router:** your home internet box. For friends outside your home to join, it
  sometimes needs setting up ([step 8](#step-8-let-friends-join-over-the-internet) explains).
- **Panel (Jarl):** Heimdall's admin page, opened in your browser.

---

## Step 1: install Git

Git downloads Heimdall Nexus and later lets the panel update itself. If you
already have Git, skip to step 2.

**Easiest way (Windows 10 and 11):** open the Start menu, type **PowerShell**,
open **Windows PowerShell** and paste:

```powershell
winget install --id Git.Git -e
```

Accept the terms if asked (type `Y` and Enter) and confirm the Windows prompt.
When it says **"Successfully installed"**, close that window.

**If `winget` does not exist** (Windows Server or an older Windows):

1. Open [git-scm.com/download/win](https://git-scm.com/download/win) in your browser.
2. Download the 64-bit installer (**Click here to download**).
3. Open the downloaded file and click **Yes** when Windows asks.
4. Click **Next** on every screen, **without changing anything**, then **Install**.
5. At the end, uncheck **View Release Notes** and click **Finish**.

> [!IMPORTANT]
> After installing Git, **close every open PowerShell window**. They only see
> Git once they are opened again.

---

## Step 2: open PowerShell as administrator

1. Click the **Start** menu (or press the Windows key).
2. Type **PowerShell**.
3. On the **Windows PowerShell** result, **right-click** and choose
   **Run as administrator**.
4. Windows asks whether to allow the app to make changes: click **Yes**.

**How to tell it worked:** the window title starts with
**Administrator: Windows PowerShell**, and the prompt shows something like
`PS C:\WINDOWS\system32>`.

**How to paste commands:** copy the command from this page, click inside the
PowerShell window and press **Ctrl + V** (or right-click). Then press **Enter**.

To check Git, paste:

```powershell
git --version
```

You should see something like `git version 2.51.0.windows.1`. If it says
**"The term 'git' is not recognized"**, close PowerShell and open it again as
administrator. If it keeps happening, redo step 1.

---

## Step 3: download Heimdall Nexus

In the same administrator window, paste these two commands, one at a time:

```powershell
git clone https://github.com/brkihel/Heimdall-Nexus.git C:\HeimdallNexus-src
cd C:\HeimdallNexus-src
```

**What they do:** the first downloads Heimdall Nexus into
`C:\HeimdallNexus-src`; the second moves into that folder. You see
`Cloning into 'C:\HeimdallNexus-src'...` and, a few seconds later, the prompt
comes back as `PS C:\HeimdallNexus-src>`.

> [!IMPORTANT]
> **Do not delete `C:\HeimdallNexus-src`.** Updates and uninstalling run from
> it later. The program itself is installed somewhere else.

Now check whether the computer meets the requirements:

```powershell
powershell -ExecutionPolicy Bypass -File .\deploy\windows\install.ps1 -Check
```

The expected result looks like:

```
Windows build 26200, 350 GB free on the data drive.
This machine can run the Heimdall Nexus installer.
```

If a red message appears, see [Common problems](#common-problems).

---

## Step 4: open the installer

```powershell
powershell -ExecutionPolicy Bypass -File .\deploy\windows\install.ps1
```

**What happens, in order:**

1. **The script checks Windows** and the free space again.
2. **It installs a Python just for Heimdall** in
   `C:\Program Files\HeimdallNexus\python`. It takes a minute or two and shows
   no window. This Python stays hidden: it never replaces or disturbs another
   Python you have. Before installing, the script checks that the installer is
   really signed by the Python Software Foundation.
3. **It opens the setup wizard in your browser.** PowerShell shows:

```
Heimdall Nexus setup is listening on 127.0.0.1, port 8765.
Open this link on this computer: http://127.0.0.1:8765/claim?token=...
Keep this terminal open until the installation finishes.
```

If the browser does not open by itself, copy the whole link starting with
`http://127.0.0.1:8765/claim?token=` into your browser's address bar.

> [!WARNING]
> **Do not close the PowerShell window** until the installation finishes. It
> does the work; the browser only shows it. If you close it by accident, run
> the same command again and pick up where you left off.

---

## Step 5: fill in the wizard

The wizard has five screens. Fields come with an example, and you can go back
to fix things before installing. Everything you choose here can be changed
later in the panel.

### Screen 1: Site

<img src="https://raw.githubusercontent.com/wiki/brkihel/Heimdall-Nexus/images/windows-wizard-1-site.webp" alt="The Site screen of the setup wizard" width="100%">

| Field | What to enter |
|---|---|
| **Site domain or IP** | Where the website and panel will open. See below which to pick. |
| **Game connection address** | The address players use in Valheim. Leave it blank to use the same as above. |
| **Configure HTTPS automatically** | Leave it **off** unless you have a domain (explained below). |

**Which address?**

- **Just to test on this PC:** `localhost`.
- **To open it from other devices at home** (phone, another PC): the computer's
  IP on your network. To find it, open another PowerShell window, type
  `ipconfig` and look for **IPv4 Address**, something like `192.168.0.25`. Use that number.
- **For a public website on the internet:** a domain of yours (for example
  `myserver.com`) already pointing at your internet's public IP.

**HTTPS** is the padlock in the browser. It only works with a real domain and
ports 80 and 443 forwarded by the router. In that case, turn it on and enter
your email: the certificate is requested and renewed by itself. With an IP or
`localhost`, leave it off; the site works normally, just without the padlock.

### Screen 2: Server

<img src="https://raw.githubusercontent.com/wiki/brkihel/Heimdall-Nexus/images/windows-wizard-2-server.webp" alt="The Server screen of the setup wizard" width="100%">

| Field | What to enter |
|---|---|
| **Server name** | The name players see. E.g. `Friends Server`. |
| **World name** | The saved world's name. Letters, numbers, spaces, `-` and `_` only. E.g. `Midgard`. |
| **UDP port** | Keep `2456`, Valheim's default. It uses this one and the next (2457). |
| **Game password** | What players type to join. **At least 5 characters**, and it cannot appear in the server name. |
| **Appear in server listings** | On: the server shows in Valheim's public list. Off: only people who know the address can join. Off is fine to start. |
| **Enable crossplay** | Lets Xbox and PC Game Pass players join, and lets people join **without opening router ports** (see [step 8](#step-8-let-friends-join-over-the-internet)). |
| **World modifiers** | The same as Valheim's "Host a server" screen: combat difficulty, death penalty, resources, raids, portals. Leave them alone for the default game. |

### Screen 3: Features

<img src="https://raw.githubusercontent.com/wiki/brkihel/Heimdall-Nexus/images/windows-wizard-3-features.webp" alt="The Features screen of the setup wizard" width="100%">

| Field | What to enter |
|---|---|
| **BepInEx** | Valheim's "mod loader". Turn it **on** for a modded server; **off** for the original game (vanilla). |
| **Modpack** | Optional. A mod pack link from [Thunderstore](https://thunderstore.io/c/valheim/) or Hexium, or the path of a `.zip` on the computer, like `C:\Mods\MyPack.zip`. Unsure? Leave it blank: mods can be installed later from the panel. |
| **Install the modpack on the server** | On: downloads and installs the pack's mods on the server. Off: the pack only shows in the website's mod list. |
| **Live data in the editor** | Information the website shows by itself: whether the server is up, how many players, the in-game day. The first three work on any server; leave them as they are. |

> [!NOTE]
> On a modded server, each player also needs the same mods on their own
> computer. Heimdall takes care of the server; players usually install mods
> with r2modman or the Thunderstore app.

### Screen 4: Administrator

<img src="https://raw.githubusercontent.com/wiki/brkihel/Heimdall-Nexus/images/windows-wizard-4-administrator.webp" alt="The Administrator screen of the setup wizard" width="100%">

| Field | What to enter |
|---|---|
| **Administrator username** | The panel login. `jarl` is fine. |
| **Panel password** | The password to sign in to the panel. **At least 10 characters.** Not the game password: this one is yours alone. |
| **Repeat password** | The same password again. |

> [!TIP]
> Keep this password in a password manager or write it down somewhere safe. If
> you forget it, you can reset it from PowerShell (see [Common problems](#common-problems)).

### Screen 5: Review

<img src="https://raw.githubusercontent.com/wiki/brkihel/Heimdall-Nexus/images/windows-wizard-5-review.webp" alt="The Review screen of the setup wizard" width="100%">

Check the summary. If something is wrong, click **Back**.

**Start Valheim after installation and at boot** decides whether the server
starts by itself:

- **On:** Valheim starts when the installation ends and whenever Windows starts.
  Good for a PC that stays on just to be a server.
- **Off:** you start it from the panel when you want. Good for a PC you also use every day.

Click **Install everything**.

### During the installation

<img src="https://raw.githubusercontent.com/wiki/brkihel/Heimdall-Nexus/images/windows-wizard-6-progress.webp" alt="The installation progress screen" width="100%">

The screen shows each step as it happens:

| Step | What is happening | Time |
|---|---|---|
| `folders`, `runtime`, `python` | Creates the folders, copies Heimdall and prepares its libraries | 1 to 3 min |
| `steamcmd` | Downloads SteamCMD, Valve's official tool to download servers | seconds |
| `valheim` | Downloads the Valheim server (about 2 GB) | **5 to 20 min** |
| `bepinex`, `modpack` | Installs the mod loader and the modpack, if you chose them | 1 to 5 min |
| `website` | Prepares and publishes the website | seconds |
| `services`, `permissions`, `firewall` | Creates the Windows services, gives each only the folders it needs and opens the firewall ports | seconds |

While Valheim downloads, the `Update state ... progress: 43.18` line shows the
percentage. It is normal for it to sit still for a while.

> [!NOTE]
> If a step fails, the message appears in red with a button to try again. Fix
> the cause (usually internet or disk space) and click it: what was already
> done is not redone.

### Installation complete

<img src="https://raw.githubusercontent.com/wiki/brkihel/Heimdall-Nexus/images/windows-wizard-7-done.webp" alt="The installation complete screen" width="100%">

When **Heimdall Nexus is ready** appears, the installation is over. You can now
close the PowerShell window.

---

## Step 6: sign in to the panel and start the server

1. Click **Open panel**, or type `http://YOUR-ADDRESS/jarl/entrar` in the
   browser (for example `http://localhost/jarl/entrar`).
2. Enter the **panel password** from screen 4.
3. You land on **Console**. Click **Ligar** (start).
4. Watch the **live log** below. The first time, Valheim generates the world,
   which takes 1 to 3 minutes. The server is ready when the line
   **`Game server connected`** appears.
5. With BepInEx, you also see **`Chainloader startup complete`**, with the number of mods loaded.

To stop, click **Desligar** (stop). The server **saves the world before it
stops**, and the log shows it. Never end the server from Task Manager: then it
does not save.

> [!NOTE]
> The panel itself is in Portuguese for now. Button names in this guide come
> with their meaning in parentheses.

---

## Step 7: join the server from Valheim

1. Open Valheim and click **Start Game**.
2. Pick your character and click **Start**.
3. Go to the **Join Game** tab, the one for joining other people's games.
4. Use the join-by-address button (**Join IP** or **Add server**, depending on
   the game version) and type:
   - **on the server's own PC:** `127.0.0.1:2456`;
   - **from another computer at home:** `SERVER-IP:2456`, for example `192.168.0.25:2456`.
5. Enter the **game password** from screen 2.

That's it, you are on your server. For friends outside your home, follow step 8.

---

## Step 8: let friends join over the internet

At home, everything already works. For people outside, the internet has to
reach your PC. There are two ways. **Start with A**, the simplest.

### Way A: crossplay (no router changes)

1. In the panel, open **Server Config**.
2. Turn on **Crossplay** and click **Salvar** (save).
3. The panel offers **Reiniciar para aplicar** (restart to apply). Click it.
4. In **Console**, wait for the server to be ready and look in the log for a line
   with **`join code`**. It carries a six-digit code.
5. Send the code to your friends. In Valheim, they go to **Join Game** and use
   the join-by-code option.

Crossplay routes the connection through a relay service, so no ports need to be
opened. It also lets Xbox and PC Game Pass players in.

### Way B: open the ports on the router

This gives the most direct connection, but every router has a different menu.
The general route:

1. **Find the router's address.** In PowerShell, type `ipconfig` and note the
   **Default Gateway**, usually `192.168.0.1` or `192.168.1.1`.
2. **Sign in to the router.** Type that number in the browser. The user and
   password are often on a sticker under the device.
3. **Find the ports section.** The name varies by brand: **Port Forwarding**,
   **Virtual Server**, **NAT** or **Applications**.
4. **Create a rule** with:
   - protocol **UDP**;
   - ports **2456 to 2457**;
   - destination IP: **your PC's IP** (the `192.168.0.25` from step 5).
5. **Save.**
6. **Find your public IP:** search "what is my ip" in the browser.
7. Friends join with **`PUBLIC-IP:2456`**, with the same button as in step 7.

> [!TIP]
> **The PC's IP can change** when the router restarts, and then the rule points
> to the wrong place. To avoid it, look for **DHCP Reservation** (or
> **Address Reservation**, **static IP**) in the router and pin your PC's IP.

> [!NOTE]
> **If nothing works even with the right rule**, your provider may use
> **CGNAT**: the IP your router gets is not public. To check, compare your
> public IP with the "WAN IP" shown in the router. If they differ, it is CGNAT;
> use **Way A (crossplay)**.

**For the website to open from the internet**, do the same with **TCP ports 80
and 443**. The installer already opened the Windows firewall: only the router is left.

---

## Step 9: get the PC ready to be a server

### Do not let the PC go to sleep

If the computer sleeps, the server stops with it. In **PowerShell as administrator**:

```powershell
powercfg /change standby-timeout-ac 0
powercfg /change hibernate-timeout-ac 0
```

This prevents sleep **while the PC is plugged in**. The screen can still turn
off as usual, which does not affect the server.

### Windows Update restarts

After a restart, **the panel and the website start by themselves**. **Valheim**
only starts by itself if you checked **Start Valheim after installation and at
boot** on screen 5. To change that later, in PowerShell as administrator:

```powershell
Set-Service heimdall-valheim -StartupType Automatic   # starts with Windows
Set-Service heimdall-valheim -StartupType Manual      # only starts from the panel
```

So that Windows Update does not restart in the middle of a game, set your
**Active hours** in Settings → Windows Update → Advanced options.

---

## Day to day

- **Start and stop:** panel → **Console**.
- **Install and update mods:** panel → **Mod Manager**.
- **Backups:** panel → **Backups** → **Criar backup agora** (create backup now).
  They can also be scheduled in **Tarefas**.
- **Change the name, password or port:** panel → **Server Config**.
- **Edit the website:** panel → **Aparência** → **Layout Editor**.

Every screen is explained in [Operations](Operations). Where the files are, if
you need them:

| What | Where |
|---|---|
| Worlds | `C:\ProgramData\HeimdallNexus\valheim\saves` |
| Backups | `C:\ProgramData\HeimdallNexus\valheim\backups` |
| Server log | `C:\ProgramData\HeimdallNexus\valheim\logs` |
| Server mods | `C:\ProgramData\HeimdallNexus\valheim\current\BepInEx\plugins` |

`C:\ProgramData` is hidden in File Explorer. To open it, paste the path in
File Explorer's address bar and press Enter.

---

## Updating Heimdall Nexus

**From the panel (the usual way):**

1. Panel → **Sobre e atualizações** (about and updates).
2. Click **Procurar atualizações** (check for updates).
3. Read the list of changes and click **Atualizar** (update).

The panel disappears for a few seconds and comes back by itself. Valheim is
**not** restarted: whoever is playing does not notice.

**From PowerShell as administrator**, if the panel does not open:

```powershell
cd C:\HeimdallNexus-src
git pull --ff-only
& "$env:ProgramFiles\HeimdallNexus\venv\Scripts\python.exe" deploy\windows\update.py
```

---

## Uninstalling or reinstalling from scratch

In **PowerShell as administrator**:

```powershell
cd C:\HeimdallNexus-src
powershell -ExecutionPolicy Bypass -File .\deploy\windows\uninstall.ps1
```

It asks you to type `REMOVE`. Without options, it removes the services, the
firewall rules and the program, but **keeps your worlds, backups, website and
settings** in `C:\ProgramData\HeimdallNexus`, so a reinstall picks up where you left off.

| Option | What it also does |
|---|---|
| `-RemoveData` | Erases worlds, backups, the website and settings too. The **full reset**. |
| `-RemovePython` | Uninstalls Heimdall's Python too. |
| `-Yes` | Asks nothing. |

> [!CAUTION]
> With `-RemoveData`, your worlds are gone for good. First download a backup
> from the panel or copy `C:\ProgramData\HeimdallNexus\valheim\saves`.

**To reinstall from scratch:**

```powershell
cd C:\HeimdallNexus-src
powershell -ExecutionPolicy Bypass -File .\deploy\windows\uninstall.ps1 -RemoveData
git pull --ff-only
powershell -ExecutionPolicy Bypass -File .\deploy\windows\install.ps1
```

---

## Sagas extension (optional)

Sagas adds the map, stories, the Armory and rankings to the website (see the
[Sagas guide](Sagas)). It needs BepInEx. With **Valheim stopped** in the panel,
in PowerShell as administrator:

```powershell
cd C:\HeimdallNexus-src
& "$env:ProgramFiles\HeimdallNexus\venv\Scripts\python.exe" deploy\windows\install-sagas.py dist\sagas\HeimdallSagas.Bridge.dll
```

Then start Valheim from the panel and follow the [Sagas guide](Sagas) from
"Set it up", step 4 (the program each player installs).

---

## Common problems

#### "The term 'git' is not recognized"

PowerShell was opened before Git was installed. Close every window and open it
again as administrator. If it keeps happening, reinstall Git (step 1).

#### "Open PowerShell as administrator and run this script again."

The window is not in administrator mode. Close it and open it again with
right-click → **Run as administrator** (step 2).

#### "...running scripts is disabled on this system..."

Run the commands exactly as written here, starting with
`powershell -ExecutionPolicy Bypass -File`. That allows only that script,
without changing anything in Windows.

#### The browser did not open the wizard

Copy the `http://127.0.0.1:8765/claim?token=...` link from PowerShell into the
browser. It only works on that computer and while PowerShell stays open.

#### The installation stopped at "Checking the site and panel through Caddy"

Another program is using port 80: IIS, Apache, XAMPP, WAMP or some older
program. To find out which, run in PowerShell:

```powershell
Get-Process -Id (Get-NetTCPConnection -LocalPort 80 -State Listen).OwningProcess
```

Close or uninstall that program and click to try again in the wizard.

#### A step failed and I do not know why

The message on screen says why. For details, logs are in
`C:\ProgramData\HeimdallNexus\logs`, one folder per service. If you need help,
open an [issue](https://github.com/brkihel/Heimdall-Nexus/issues) with the
message, without passwords and without links containing `token=`.

#### The server never gets ready (no "Game server connected")

The first time, wait up to 3 minutes. If it does not come, read the last lines
of the log in Console: mod errors show there. To test without mods, turn off
BepInEx in Server Config and start the server again.

#### My friends cannot join

Use crossplay (step 8, way A). If you prefer opening ports, check the router
rule: protocol **UDP**, ports **2456-2457** and the right PC IP.

#### I forgot the panel password

In PowerShell as administrator:

```powershell
$app = "$env:ProgramFiles\HeimdallNexus\app"
& "$env:ProgramFiles\HeimdallNexus\venv\Scripts\python.exe" -X utf8 "$app\deploy\windows\run.py" "$app\servicos\painel\definir-senha.py"
```

Type the new password twice. It does not show while you type, which is normal.

#### The antivirus blocked something

Heimdall uses Valve's official server, Caddy (the website server) and WinSW
(which turns programs into services). All of them are downloaded from their
official sources and checked before they run. If the antivirus complains,
allow the `C:\Program Files\HeimdallNexus` folder.

---

## Frequently asked questions

#### Can I play on the same computer that runs the server?

Yes. Join with `127.0.0.1:2456`. Just mind the memory: 16 GB is comfortable for both.

#### Do I need to keep PowerShell open after installing?

No. It is only needed during the installation. The server, the panel and the
website are services and run on their own.

#### I already have a world in my Valheim. Can I use it?

Yes. The game's worlds are in
`%USERPROFILE%\AppData\LocalLow\IronGate\Valheim\worlds_local`. In the panel,
open **Mundo** → **Usar um mundo gerado no jogo** (use a world made in the game)
and follow the instructions on screen.

#### Can I change the server name or password later?

Yes, in **Server Config**. The change applies on the server's next restart.

#### Does Heimdall make my PC more vulnerable?

Each part runs with its own Windows account, with no password and no
administrator rights, and only sees its own folders. The only privileged part
serves a fixed list of actions, and the panel asks for a password. Still, only
open router ports if you want friends from outside to join.

---

## Quick reference for veterans

The whole installation, in PowerShell as administrator:

```powershell
git clone https://github.com/brkihel/Heimdall-Nexus.git C:\HeimdallNexus-src
cd C:\HeimdallNexus-src
powershell -ExecutionPolicy Bypass -File .\deploy\windows\install.ps1   # -Direct: wizard over the network (HTTP)
```

`install.ps1 -Direct` is for installing on a Windows Server from another
computer: the wizard listens on the network and prints a link with the
server's IP. It is plain HTTP; use it only on a network you trust and allow TCP port 8765.

**Where things live**

| Path | Contents |
|---|---|
| `C:\Program Files\HeimdallNexus\app` | Service code (administrators only can write) |
| `C:\Program Files\HeimdallNexus\python`, `\venv` | Private Python and libraries |
| `C:\Program Files\HeimdallNexus\services` | WinSW and each service definition (`.xml`) |
| `C:\Program Files\HeimdallNexus\tools` | Caddy |
| `C:\ProgramData\HeimdallNexus\valheim\current` | The game (SteamCMD), BepInEx and mods |
| `C:\ProgramData\HeimdallNexus\valheim\saves` | Worlds |
| `C:\ProgramData\HeimdallNexus\valheim\server.env` | Launch settings (Jarl → Server Config) |
| `C:\ProgramData\HeimdallNexus\etc\heimdall.env` | Installation settings (Linux's `/etc/heimdall-nexus/heimdall.env`) |
| `C:\ProgramData\HeimdallNexus\state\site` | Editable website pages |
| `C:\ProgramData\HeimdallNexus\web` | The published website, served by Caddy |
| `C:\ProgramData\HeimdallNexus\logs\<service>` | Each service's logs |

`C:\ProgramData\HeimdallNexus` does not inherit Windows permissions: by default
only SYSTEM and administrators get in, and each service gets only the folders it needs.

**Services**

| Service | Account | Role |
|---|---|---|
| `heimdall-executor` | LocalSystem | The only privileged part; serves a fixed list of actions |
| `heimdall-panel` | `NT SERVICE\heimdall-panel` | The panel (Jarl) on 127.0.0.1:8791 |
| `heimdall-valheim` | `NT SERVICE\heimdall-valheim` | The Valheim server |
| `heimdall-web` | `NT SERVICE\heimdall-web` | Caddy: website, panel proxy and HTTPS |
| `heimdall-jobs` | LocalSystem | Public status, saga feed and scheduled tasks |
| `heimdall-sagas-jobs` | `NT SERVICE\heimdall-sagas-jobs` | Sagas import, stories and map |

```powershell
Get-Service heimdall-*                  # state of all services
Restart-Service heimdall-panel          # restart the panel without touching the game
Stop-Service heimdall-valheim           # stop the game (it saves the world first)
Get-Content C:\ProgramData\HeimdallNexus\valheim\logs\heimdall-valheim.log -Tail 50 -Wait
```

**Differences from Linux**

| On Linux | On Windows |
|---|---|
| systemd and timers | Windows services (WinSW) and two job services |
| journald | Per-service log files; the game's starts fresh on each start and keeps the 3 previous runs |
| Nginx and Certbot | Caddy, with automatic HTTPS |
| `valheim` and panel users | `NT SERVICE\...` virtual accounts |
| Executor unix socket | 127.0.0.1:8792 with mutual shared-secret authentication |
| `deploy/update.sh` | `deploy\windows\update.py` |
| `deploy/reset-vm.sh` | `deploy\windows\uninstall.ps1 -RemoveData` |
| `deploy/install-sagas-extension.sh` | `deploy\windows\install-sagas.py` |

On stop, Windows sends Ctrl+C to Valheim, which saves the world and exits; the
service waits up to 150 seconds before forcing it. BepInEx is loaded by
`winhttp.dll` (Doorstop); with it unchecked, the launcher turns it off even if
the file is in the folder. The full design is in
[`docs/WINDOWS.md`](https://github.com/brkihel/Heimdall-Nexus/blob/main/docs/WINDOWS.md).
