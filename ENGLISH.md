# Cheers.Co for Windows

[**Download the x64 installer · 45 MB**](https://github.com/CheersCo/cheers-co/releases/download/v0.1.0/CheersCo-Setup.exe) · [Release notes](https://github.com/CheersCo/cheers-co/releases/tag/v0.1.0) · [Bahasa Indonesia](README.md)

Build a virtual network, disconnect a cable and trace the packet that fails to arrive. Cheers.Co includes 11 offline labs covering cabling, DHCP, websites, wireless networks, VLANs, STP, routing, OSPF, IPv6, PAT and ACLs.

![Two virtual LANs connected by routers in the Cheers.Co desktop app on Linux](images/workspace.png)

## Before you install

Version 0.1.0 is a preview. The installer and application have yet to be tested on Windows. Back up important projects before upgrading.

| Component | Guidance |
| --- | --- |
| System | Windows 10 or 11 on an Intel or AMD x64 processor is the target. |
| Memory | Start with 4 GB of system RAM for small labs. The minimum has yet to be measured. |
| Storage | Allow 250 MB for download and installation, plus space for projects. The installed files occupy about 111 MB. |
| Display | 1366 × 768 or larger recommended. The smallest window is 820 × 540. |
| Connectivity | Download once. Setup includes Qt and its supporting libraries. Labs work offline. |

## Install and launch

1. Sign in with a GitHub account that has access to this repository. Under [release assets](https://github.com/CheersCo/cheers-co/releases/tag/v0.1.0), download only **CheersCo-Setup.exe**. The automatic source archives contain documentation.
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

## Update, repair or remove

Close Cheers.Co and back up your `.chr` files outside the installation folder. Press **Win + R** and enter `%LOCALAPPDATA%\Programs`.

- **Update or repair** — Setup stops if the folder already exists. Rename `CheersCo` to an unused name such as `CheersCo-backup`, run setup and check your projects before deleting the old copy. Keep the executable and its libraries together.
- **Setup failed** — Check available space and write access to the folder. If setup created the application folder, try launching the executable first.
- **Remove** — This preview uses manual removal. Delete only the `CheersCo` installation folder. Press **Win + R**, enter `shell:programs` and delete the **Cheers.Co** shortcut if present.

[Report a problem](https://github.com/CheersCo/cheers-co/issues/new/choose) with your Windows version, steps to reproduce and the error message. Remove personal information from screenshots.
