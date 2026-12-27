# Cheers.Co for Arch Linux and Windows

[**Arch Linux x86_64 · 1.07 MB**](https://github.com/CheersCo/cheers-co/releases/download/v0.1.0/cheers-co-0.1.0-1-x86_64.pkg.tar.zst) · [Linux guide](#arch-linux) · [**Windows x64 · 45 MB**](https://github.com/CheersCo/cheers-co/releases/download/v0.1.0/CheersCo-Setup.exe) · [Release notes](https://github.com/CheersCo/cheers-co/releases/tag/v0.1.0) · [Bahasa Indonesia](README.md)

Build a virtual network, disconnect a cable and trace the packet that fails to arrive. Cheers.Co includes 11 offline labs covering cabling, DHCP, websites, wireless networks, VLANs, STP, routing, OSPF, IPv6, PAT and ACLs.

![Two virtual LANs connected by routers in the Cheers.Co desktop app on Linux](images/workspace.png)

## Before you install

Version 0.1.0 is a preview. The installer and application have yet to be tested on Windows. Back up important projects before upgrading.

| Component | Guidance |
| --- | --- |
| System | Arch Linux x86_64 with a graphical desktop or Windows 10/11 x64. |
| Memory | Start with 4 GB of system RAM for small labs. The minimum has yet to be measured. |
| Storage | Linux uses about 3.1 MB plus Qt dependencies. On Windows, allow 250 MB for download and installation, plus space for projects. The installed files occupy about 111 MB. |
| Display | 1366 × 768 or larger recommended. The smallest window is 820 × 540. |
| Connectivity | On Arch, pacman downloads missing dependencies. Windows setup includes its runtime. Labs work offline. |

## Arch Linux

1. [Download the x86_64 package](https://github.com/CheersCo/cheers-co/releases/download/v0.1.0/cheers-co-0.1.0-1-x86_64.pkg.tar.zst). Open a terminal in the download directory. Leave the package compressed.
2. The package is unsigned. You can optionally run `sha256sum cheers-co-0.1.0-1-x86_64.pkg.tar.zst` and compare the result with `c1e41097b0ad639be8f4925065eb6a6504886e0803bcd50370c07f1803a9896f`. Stop if they differ.
3. Install with pacman. Review the download size and confirm. Pacman resolves Qt 6.12 or later, including `qt6-base`, `qt6-declarative` and `qt6-svg`.

```bash
sudo pacman -U ./cheers-co-0.1.0-1-x86_64.pkg.tar.zst
```

4. Open **Cheers.Co** from your desktop menu or run `cheers-co` as a regular user. Press **F4** and choose [Connect](#try-the-connect-lab).
5. If the window is blank, try `QT_QUICK_BACKEND=software cheers-co`. To test the simulation without a desktop, run `cheers-co --demo`.

**Update** — Save your projects, close the app, download the new release and repeat the install command with the new filename. This local package does not update automatically.

**Remove** — Run `sudo pacman -R cheers-co`. Your personal project files remain in place.

This package targets Arch Linux x86_64. Packages for Debian, Ubuntu, Fedora and ARM are not available yet.

## Windows installation

1. No GitHub account is required. Under [release assets](https://github.com/CheersCo/cheers-co/releases/tag/v0.1.0), download only **CheersCo-Setup.exe**. The automatic source archives contain documentation.
2. To verify the download, run `Get-FileHash .\CheersCo-Setup.exe -Algorithm SHA256` in PowerShell from the download folder. Compare the hash below, ignoring case. If it differs, stop and download the file again from the release.
3. Open the installer, check the destination and choose **OK**. Setup installs for your Windows account.
4. Choose **Yes** to launch. Later, search for **Cheers.Co** in Start. If the shortcut is missing, press **Win + R** and enter `%LOCALAPPDATA%\Programs\CheersCo\CheersCo.exe`.

**SHA-256**

```text
68033a9daf99134e5c1e532143aefef31a13afe43997253156527e4cbd363c6e
```

## Try the Connect lab

1. Save any open project. Press **F4** or select **Help → Practice and exams**. Leave **Exam mode** off and choose **Connect**.
2. Select **Connections → Copper Straight-Through**. Click **PC0** and select **Fa0**, then click **Switch0** and select **Fa0/1**.
3. Select **Check my work**. A score of **100** means the link is active and PC0 can ping Server0.
4. Press **Ctrl + Shift + S** to save a `.chr` project in Documents. Use **Ctrl + O** to reopen it.

![The practice menu with Connect at the top](images/practice.png)

Use **Ctrl + P** to try ping or traceroute. Press **F6** for **Simulation** and choose an event to inspect the packet. **Replay** shows the recorded trace. **Retry** runs the traffic again with your current configuration.

## Update, repair or remove on Windows

Close Cheers.Co and back up your `.chr` files outside the installation folder. Press **Win + R** and enter `%LOCALAPPDATA%\Programs`.

- **Update or repair** — Setup stops if the folder already exists. Rename `CheersCo` to an unused name such as `CheersCo-backup`, run setup and check your projects before deleting the old copy. Keep the executable and its libraries together.
- **Setup failed** — Check available space and write access to the folder. If setup created the application folder, try launching the executable first.
- **Remove** — This preview uses manual removal. Delete only the `CheersCo` installation folder. Press **Win + R**, enter `shell:programs` and delete the **Cheers.Co** shortcut if present.

[Report a problem](https://github.com/CheersCo/cheers-co/issues/new/choose) with your operating system and app versions, steps to reproduce and the error message. Remove personal information from screenshots.
