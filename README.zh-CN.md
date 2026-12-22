<p align="center">
  <a href="https://orza.hiboot.cn/zh/">
    <img src="https://orza.hiboot.cn/assets/icon-192.png" width="80" height="80" alt="Orza">
  </a>
</p>

<h1 align="center">Orza</h1>

<p align="center">
  <a href="README.md">English</a> · <strong>简体中文</strong>
</p>

<p align="center">
  <strong>本地优先的服务器工作台</strong><br>
  在同一个主机标签页里使用 SSH 终端、传输文件、排查服务和管理容器。
</p>

<p align="center">
  <a href="https://github.com/kse-music/orza-releases/releases/latest">
    <img src="https://img.shields.io/github/v/release/kse-music/orza-releases?style=for-the-badge&amp;logo=github&amp;label=Windows%20x64&amp;labelColor=16293D&amp;color=087A79" alt="下载 Orza 最新正式版 · Windows x64">
  </a>
</p>

<p align="center">
  <a href="https://github.com/kse-music/orza-releases/releases/latest"><strong>下载最新版</strong></a> ·
  <a href="https://github.com/kse-music/orza-releases/releases">历史版本</a> ·
  <a href="https://orza.hiboot.cn/zh/">官网</a> ·
  <a href="https://orza.hiboot.cn/docs/">使用文档</a> ·
  <a href="https://github.com/kse-music/orza-releases/issues">问题反馈</a>
</p>

![Orza 主机工作区，左侧按环境整理主机，右侧分屏查看 Compose 和 Nginx 配置](https://orza.hiboot.cn/assets/workspace/terminal.webp)

## 下载与更新

本仓库提供 Orza 官方安装包和更新说明。请在[最新正式版](https://github.com/kse-music/orza-releases/releases/latest)页面底部展开 **Assets**，选择适合你的 Windows x64 安装包。

| 安装包 | 文件名后缀 | 适用场景 |
| --- | --- | --- |
| **标准包** | `_x64-setup.exe` | 适合日常安装。若缺少 WebView2，安装器会联网下载。 |
| 离线包 | `_x64-offline-setup.exe` | 内含 WebView2，可复制到离线电脑安装。仅部分版本提供。 |

`latest.json` 和 `.sig` 供更新程序使用。GitHub 自动生成的 **Source code** 压缩包只包含本仓库的文件，安装客户端时无需下载。

> **首次切换到 Orza**
>
> 如果你使用的是更名前的 Windows 客户端，内置更新器无法直接升级到 Orza。等 **Assets** 中出现以 `Orza_` 开头的安装包后，请先保存工作并正常退出旧版，再手动安装一次 Orza。请保留原数据目录和系统凭据，避免同时运行两个客户端。

Orza 的 Windows x64 安装版可在 **设置 → 关于 → 软件更新** 检查新版。手动升级前请保存工作并退出 Orza，详见[安装与升级指南](https://orza.hiboot.cn/docs/installation.html)。

## 连接第一台主机

Orza 通过 SSH 和 SFTP 直接连接服务器，无需注册云账号，也无需在服务器上安装额外的 Agent。主机配置保存在本机，密码和私钥由操作系统凭据库管理。

1. 在首页点击 **新建主机**，填写地址、端口和用户名，选择密码或私钥认证。
2. 点击 **测试连接**。首次连接时，通过服务器控制台或管理员核对 SSH 主机指纹，确认一致后再信任。
3. 测试通过后保存，双击主机打开工作区。可以在一个终端窗格里查看日志，在另一个窗格里验证服务响应。

## 主机工作区

<table>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://orza.hiboot.cn/docs/files.html">SFTP 文件管理</a></strong>
      <p>并排浏览本地和远程目录，后台传输文件，中断后可继续上传。</p>
      <img src="https://orza.hiboot.cn/assets/workspace/files.webp" alt="SFTP 双栏视图，左侧是本地文件，右侧是远程目录">
    </td>
    <td width="50%" valign="top">
      <strong>Linux 系统管理</strong>
      <p>查看 CPU、内存和网卡趋势，按端口查找进程，排查服务异常。</p>
      <img src="https://orza.hiboot.cn/assets/workspace/system.webp" alt="Linux 主机的资源用量、网卡速率和磁盘挂载点">
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://orza.hiboot.cn/docs/docker.html">Docker 与 Compose</a></strong>
      <p>启用并授权 Docker 插件后，查看容器日志、进入 Shell 或管理 Compose 项目。</p>
      <img src="https://orza.hiboot.cn/assets/workspace/docker.webp" alt="Docker 容器列表、运行状态和端口映射">
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://orza.hiboot.cn/docs/assistant.html">AI 运维助手</a></strong>
      <p>绑定模型后，结合主机状态分析故障，预览操作计划，按所选审批模式执行并复查。</p>
      <img src="https://orza.hiboot.cn/assets/workspace/assistant.webp" alt="AI 助手分析容器状态，底部可选择模型和审批模式">
    </td>
  </tr>
</table>

## 帮助与反馈

遇到问题可先查阅[常见问题与排障](https://orza.hiboot.cn/docs/troubleshooting.html)。如需[提交 Issue](https://github.com/kse-music/orza-releases/issues)，请附上客户端版本、操作系统、复现步骤和实际结果。公开日志或截图前，请隐去主机地址、账号、密钥和其他敏感信息。

[首次连接教程](https://orza.hiboot.cn/docs/quickstart.html) · [插件开发者中心](https://orza.hiboot.cn/developers/) · [安全与隐私](https://orza.hiboot.cn/docs/security.html) · [版权与许可](https://orza.hiboot.cn/docs/license.html)
