<p align="center">
  <a href="https://orza.hiboot.cn/">
    <img src="https://orza.hiboot.cn/assets/icon-192.png" width="80" height="80" alt="Orza">
  </a>
</p>

<h1 align="center">Orza</h1>

<p align="center">
  <strong>English</strong> · <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <strong>A local-first workspace for your servers</strong><br>
  Open SSH terminals, transfer files, troubleshoot services and manage containers in one tab per host.
</p>

<p align="center">
  <a href="https://github.com/kse-music/orza-releases/releases/latest">
    <img src="https://img.shields.io/github/v/release/kse-music/orza-releases?style=for-the-badge&amp;logo=github&amp;label=Windows%20x64&amp;labelColor=16293D&amp;color=087A79" alt="Download the latest Orza release for Windows x64">
  </a>
</p>

<p align="center">
  <a href="https://github.com/kse-music/orza-releases/releases/latest"><strong>Download latest release</strong></a> ·
  <a href="https://github.com/kse-music/orza-releases/releases">All releases</a> ·
  <a href="https://orza.hiboot.cn/">Website</a> ·
  <a href="https://orza.hiboot.cn/en/docs/">User guide</a> ·
  <a href="https://github.com/kse-music/orza-releases/issues">Report an issue</a>
</p>

![Orza host list and split SSH terminal showing Compose and Nginx configuration files side by side](https://orza.hiboot.cn/assets/workspace/en/terminal.webp)

## Downloads and updates

This repository hosts official Orza installers and release notes. Open the [latest release](https://github.com/kse-music/orza-releases/releases/latest), expand **Assets** and choose a Windows x64 installer.

| Installer | Filename ends in | When to use it |
| --- | --- | --- |
| **Standard** | `_x64-setup.exe` | Recommended for most users. Downloads WebView2 if needed. |
| Offline | `_x64-offline-setup.exe` | Includes WebView2 for computers without internet access. Available with select releases. |

You only need the installer. The updater uses `latest.json` and `.sig` files. GitHub’s **Source code** archives contain the files in this release repository.

> **Switching to Orza on Windows**
>
> If you installed the app under its previous name, the built-in updater cannot make the switch. Once an installer with the `Orza_` prefix appears in **Assets**, save your work, quit the old client and run the installer manually. Keep your data directory and system credentials. Do not run both clients at the same time.

In Orza for Windows x64, go to **Settings → About → Software updates** to check for updates. If you update manually, save your work and quit Orza before running the new installer. See the [installation guide](https://orza.hiboot.cn/en/docs/installation.html).

## Connect to your first host

Orza connects directly over SSH and SFTP. You can get started without a cloud account or a remote agent. Host settings stay on your computer, and your operating system’s credential store manages passwords and private keys.

1. On **Home**, select **New host**. Enter the address, port and username, then choose password or public key authentication.
2. Select **Test connection**. Before trusting the host for the first time, verify its SSH fingerprint through the server console or with a trusted administrator.
3. Once the test succeeds, save the host and double-click it to open its workspace. Try following logs in one terminal pane while testing the service in another.

## Host workspace

<table>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://orza.hiboot.cn/en/docs/files.html">SFTP file manager</a></strong>
      <p>Browse local and remote folders side by side, transfer files in the background and resume interrupted uploads.</p>
      <img src="https://orza.hiboot.cn/assets/workspace/en/files.webp" alt="SFTP browser with local files on the left and a remote directory on the right">
    </td>
    <td width="50%" valign="top">
      <strong>Linux system management</strong>
      <p>Track CPU, memory and network usage. Find the process listening on a port when a service stops responding.</p>
      <img src="https://orza.hiboot.cn/assets/workspace/en/system.webp" alt="Linux resource usage, network traffic and disk space by mount point">
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://orza.hiboot.cn/en/docs/docker.html">Docker and Compose</a></strong>
      <p>Enable the Docker plugin and grant it access to inspect container logs, open a shell and manage Compose projects.</p>
      <img src="https://orza.hiboot.cn/assets/workspace/en/docker.webp" alt="Docker containers with their status and port mappings">
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://orza.hiboot.cn/en/docs/assistant.html">AI assistant</a></strong>
      <p>Connect a model to investigate issues using host data. Review the plan, choose an approval mode and check the results.</p>
      <img src="https://orza.hiboot.cn/assets/workspace/en/assistant.webp" alt="AI assistant reviewing container status with model and approval controls below the conversation">
    </td>
  </tr>
</table>

## Help and feedback

Start with the [troubleshooting guide](https://orza.hiboot.cn/en/docs/troubleshooting.html). When [reporting an issue](https://github.com/kse-music/orza-releases/issues), include your Orza version, operating system, steps to reproduce and what happened. Remove host addresses, usernames, keys and other sensitive details from logs and screenshots before sharing them publicly.

[First connection tutorial](https://orza.hiboot.cn/en/docs/quickstart.html) · [Plugin developer center](https://orza.hiboot.cn/en/developers/) · [Security and privacy](https://orza.hiboot.cn/en/docs/security.html) · [Copyright and licensing](https://orza.hiboot.cn/en/docs/license.html)
