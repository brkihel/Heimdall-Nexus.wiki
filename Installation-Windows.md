# Installation on Windows

Heimdall Nexus runs natively on Windows: the Valheim server, the panel and the
site become Windows services that start with the machine. No WSL, Docker or
Linux machine is needed.

> [!NOTE]
> Windows support lives on the **`dev/windows`** branch while it is tested on
> more machines. The commands below already use that branch. Once it is part
> of a stable release, this page switches to `main`.

**New here?** Follow sections 1 to 6 in order.
**Already run Valheim servers?** Jump to the [quick reference](#quick-reference-for-veterans).

## What you need

| | Minimum |
|---|---|
| System | Windows 10 (1809 or newer), Windows 11 or Windows Server 2019/2022, **64-bit** |
| Memory | 8 GB. The Valheim server alone uses 2 to 4 GB |
| Disk | 10 GB free on the Windows drive for the game, worlds and backups |
| Network | Internet to download the game; port **80** free for the site |
| Account | A Windows **administrator** account |
| Git | [Git for Windows](https://git-scm.com/download/win), installed for all users |

Git downloads Heimdall now and lets the panel update itself later. You can
download the branch as a `.zip` from GitHub instead, but then panel updates do
not work.

## 1. Open PowerShell as administrator

Open the Start menu, type **PowerShell**, right-click **Windows PowerShell**
and choose **Run as administrator**. Confirm the Windows prompt.

Every command on this page runs in that window.

## 2. Download Heimdall Nexus

```powershell
git clone --branch dev/windows https://github.com/brkihel/Heimdall-Nexus.git C:\HeimdallNexus-src
cd C:\HeimdallNexus-src
```

`C:\HeimdallNexus-src` is only the installation source. Any folder works except
`Program Files`: the installer copies the code there by itself. **Keep this
folder**, because updates and uninstalling run from it.

To check the machine before installing:

```powershell
powershell -ExecutionPolicy Bypass -File .\deploy\windows\install.ps1 -Check
```

## 3. Open the installer

```powershell
powershell -ExecutionPolicy Bypass -File .\deploy\windows\install.ps1
```

What happens:

1. The script checks Windows and the free space.
2. It installs a **private Python for Heimdall** in
   `C:\Program Files\HeimdallNexus\python`. It stays out of PATH, so it never
   replaces or disturbs another Python you have. Before running the Python
   installer, the script checks that it is signed by the Python Software
   Foundation.
3. It opens the visual wizard in your browser.

If the browser does not open, copy the `http://127.0.0.1:8765/claim?token=...`
link shown in PowerShell. **Keep the PowerShell window open until the
installation finishes.**

> [!TIP]
> Installing on a Windows Server from your own computer, without a browser on
> the server? Use `install.ps1 -Direct`. The wizard listens on the network and
> prints a link with the server's IP. It is plain HTTP: use it only on a
> network you trust, and allow TCP port 8765 in the firewall.

## 4. Fill in the five screens

1. **Site.**
   - In **Site domain or IP**, enter the site address:
     - `localhost` for a test on this PC only;
     - the machine's IP on your network (see `ipconfig`) to open it from other devices;
     - a domain, if the site will be public.
   - Turn on **HTTPS** only with a public domain pointing at the machine and
     ports 80 and 443 forwarded by the router. The certificate is then issued
     and renewed by itself.
2. **Server.**
   - Server name, world name and UDP port (default `2456`).
   - The game password: at least 5 characters, and it cannot appear in the server name.
   - The **world modifiers** are the same as Valheim's "Host a server" screen.
3. **Features.**
   - Check **BepInEx** for a modded server; leave it unchecked for vanilla.
   - The modpack is optional: paste the Hexium or Thunderstore link, or the
     full path of a `.zip` on the machine (for example `C:\Mods\MyPack.zip`).
4. **Administrator.**
   - The panel login and password, at least 10 characters.
   - Windows has no system account to choose: each service gets its own
     account, created automatically.
5. **Review.** Decide whether Valheim starts when the installation ends and
   whenever Windows starts. If unchecked, start it from the panel.

Click install and follow the progress. Downloading Valheim (about 2 GB) takes
5 to 20 minutes depending on your connection. If a step fails, the message
appears on screen; fix the cause and retry in the same wizard, without
starting over.

## 5. First steps in the panel

At the end you get two links: the site and the panel,
`http://YOUR-ADDRESS/jarl/entrar`. Sign in with the login you created, then:

1. In **Console**, click **Ligar** (start). The live log appears and, after a
   minute or two, shows `Game server connected`.
2. In Valheim, use **Join IP**:
   - `127.0.0.1:2456` if the game runs on the same PC;
   - `MACHINE-IP:2456` from another computer on the network.
3. With BepInEx, the log shows `Chainloader startup complete` and how many mods loaded.
4. Explore the rest: see [Operations](Operations) and the [Layout Editor](Visual-Editor).

To stop, use **Desligar** (stop) in Console. The server saves the world before
it stops, and the log shows it.

## 6. Make the server reachable from outside (optional)

For friends to join over the internet, forward **UDP 2456 and 2457** on your
router to the machine's IP. For a public site, forward **TCP 80 and 443**. The
installer already allowed these ports in the Windows firewall.

No access to the router? Turn on **Crossplay** in Server Config. Valheim then
connects players through a relay service, with no ports to open, and prints a
join code in the log.

## Updating

**From the panel (the usual way):** Jarl → **Sobre e atualizações** →
**Procurar atualizações** → review the changes → **Atualizar**. The panel
pauses for a few seconds and comes back by itself. Valheim is **not** restarted.

**From PowerShell as administrator:**

```powershell
cd C:\HeimdallNexus-src
git pull --ff-only
& "$env:ProgramFiles\HeimdallNexus\venv\Scripts\python.exe" deploy\windows\update.py
```

## Uninstalling

```powershell
cd C:\HeimdallNexus-src
powershell -ExecutionPolicy Bypass -File .\deploy\windows\uninstall.ps1
```

Without options it removes the services, firewall rules and code, but **keeps
worlds, backups, the site and settings** in `C:\ProgramData\HeimdallNexus`. It
asks you to type `REMOVE` first.

| Option | What it also does |
|---|---|
| `-RemoveData` | Erases worlds, backups, the site and settings too. The full reset. |
| `-RemovePython` | Uninstalls Heimdall's private Python too. |
| `-Yes` | Asks nothing (for scripts). |

To install from scratch again: `uninstall.ps1 -RemoveData`, then `git pull`
and `install.ps1`.

## Sagas extension (optional)

With BepInEx installed and **Valheim stopped**:

```powershell
cd C:\HeimdallNexus-src
& "$env:ProgramFiles\HeimdallNexus\venv\Scripts\python.exe" deploy\windows\install-sagas.py dist\sagas\HeimdallSagas.Bridge.dll
```

Then start Valheim from Console and follow the [Sagas guide](Sagas) from
"Set it up", step 4 (the player client). Players use the same client on both systems.

## Common problems

- **"Open PowerShell as administrator".** The window is not elevated. Close it
  and open it again with right-click → Run as administrator.
- **"running scripts is disabled on this system".** Run the scripts exactly as
  shown, with `powershell -ExecutionPolicy Bypass -File`. That allows only that
  script, without changing the Windows policy.
- **The site does not open, or the installation stops at "Checking the site and
  panel through Caddy".** Another program uses port 80 (IIS, Apache, XAMPP, old
  Skype). Find it with
  `Get-NetTCPConnection -LocalPort 80 -State Listen | Select OwningProcess`,
  stop it and retry in the wizard.
- **Friends cannot see the server.** Check the UDP port forwarding on the
  router. The installer already opened the Windows firewall.
- **The antivirus blocked something.** Heimdall runs `valheim_server.exe`
  (Valve), Caddy and WinSW (the service manager). All are downloaded from their
  official sources and checked by signature or hash. Allow
  `C:\Program Files\HeimdallNexus` in the antivirus if needed.
- **Something failed and you want to know why.** Logs are in
  `C:\ProgramData\HeimdallNexus\logs`, one folder per service, and the game log
  is in `C:\ProgramData\HeimdallNexus\valheim\logs`.

## Quick reference for veterans

The whole installation, in PowerShell as administrator:

```powershell
git clone --branch dev/windows https://github.com/brkihel/Heimdall-Nexus.git C:\HeimdallNexus-src
cd C:\HeimdallNexus-src
powershell -ExecutionPolicy Bypass -File .\deploy\windows\install.ps1   # -Direct to install over the network
```

**Where things live**

| Path | Contents |
|---|---|
| `C:\Program Files\HeimdallNexus\app` | Service code (administrators only can write) |
| `C:\Program Files\HeimdallNexus\python`, `\venv` | Private Python and libraries |
| `C:\Program Files\HeimdallNexus\services` | WinSW and each service definition (`.xml`) |
| `C:\ProgramData\HeimdallNexus\valheim\current` | The game (SteamCMD), BepInEx and mods |
| `C:\ProgramData\HeimdallNexus\valheim\saves` | Worlds |
| `C:\ProgramData\HeimdallNexus\valheim\server.env` | Launch settings (Jarl → Server Config) |
| `C:\ProgramData\HeimdallNexus\valheim\backups` | Backups |
| `C:\ProgramData\HeimdallNexus\etc\heimdall.env` | Installation settings (Linux's `/etc/heimdall-nexus/heimdall.env`) |
| `C:\ProgramData\HeimdallNexus\state\site` | Editable site pages |
| `C:\ProgramData\HeimdallNexus\web` | The published site, served by Caddy |
| `C:\ProgramData\HeimdallNexus\logs\<service>` | Each service's logs |

`C:\ProgramData\HeimdallNexus` does not inherit Windows permissions: by
default only SYSTEM and administrators get in, and each service gets only the
folders it needs.

**Services**

| Service | Account | Role |
|---|---|---|
| `heimdall-executor` | LocalSystem | The only privileged part; serves a fixed list of actions |
| `heimdall-panel` | `NT SERVICE\heimdall-panel` | The panel (Jarl) on 127.0.0.1:8791 |
| `heimdall-valheim` | `NT SERVICE\heimdall-valheim` | The Valheim server |
| `heimdall-web` | `NT SERVICE\heimdall-web` | Caddy: site, panel proxy and HTTPS |
| `heimdall-jobs` | LocalSystem | Public status, saga feed and scheduled tasks |
| `heimdall-sagas-jobs` | `NT SERVICE\heimdall-sagas-jobs` | Sagas import, stories and map |

`NT SERVICE\...` accounts are virtual accounts: no password, no interactive
logon, and access only to what the installer granted.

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
service waits up to 150 seconds before forcing it. On Windows BepInEx is
loaded by `winhttp.dll` (Doorstop). With BepInEx unchecked, the launcher turns
it off even if the file is in the folder.
