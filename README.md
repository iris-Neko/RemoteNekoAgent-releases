# RemoteNekoAgent

在手机和电脑上统一使用你自己电脑上的编程 Agent（Claude Code、Codex、Antigravity、Cursor 等）：看会话、发消息、审批操作，多台机器一个界面。

这个仓库只放安装包，在 [Releases](https://github.com/iris-Neko/RemoteNekoAgent-releases/releases/latest) 下载。每个版本都带 `SHA256SUMS.txt`。

> 目前是内测版，问题和建议直接告诉作者。

## 开始用

**前提**：要用的 Agent 已经装在电脑上并登录好（比如终端里 `claude` 能正常对话）。RemoteNekoAgent 只是远程操作它们，用的是你自己的账号，不经过任何第三方服务器。

1. **电脑上装桌面端**（装在跑 Agent 的那台电脑上）
   - Windows：[RemoteNekoAgent-windows-x64-setup.exe](https://github.com/iris-Neko/RemoteNekoAgent-releases/releases/latest/download/RemoteNekoAgent-windows-x64-setup.exe)（未签名，SmartScreen 提示时点"更多信息" → "仍要运行"）
   - macOS（Apple Silicon）：[RemoteNekoAgent-macos.zip](https://github.com/iris-Neko/RemoteNekoAgent-releases/releases/latest/download/RemoteNekoAgent-macos.zip)，解压后拖进"应用程序"，第一次右键 → 打开
   - Linux：[AppImage](https://github.com/iris-Neko/RemoteNekoAgent-releases/releases/latest/download/RemoteNekoAgent-linux-x64.AppImage)、[deb](https://github.com/iris-Neko/RemoteNekoAgent-releases/releases/latest/download/RemoteNekoAgent-linux-x64.deb) 或 [通用安装程序](https://github.com/iris-Neko/RemoteNekoAgent-releases/releases/latest/download/RemoteNekoAgent-linux-x64-installer.run)
2. **第一次打开桌面端**，它会显示"Use this computer"，点 Install。它会在本机装好并启动后台服务（node），设成开机自动运行，然后自动连上。
3. **手机**（Android 64 位）：装 [RemoteNekoAgent-android-arm64.apk](https://github.com/iris-Neko/RemoteNekoAgent-releases/releases/latest/download/RemoteNekoAgent-android-arm64.apk)。在电脑桌面端点机器栏的"+"（Add a machine）→ Pair your phone，会直接显示二维码（第一次会自动允许局域网访问，Windows 问是否允许专用网络时选允许）。手机上点 Scan the code on your computer 扫它。

手机和电脑在同一个局域网时直接能连。在外面用，需要手机能访问到这台电脑，最省事的是两边都装 [Tailscale](https://tailscale.com/)（免费），再在"This computer"里用"Add an outside address"加上电脑的 Tailscale 地址（`https://<Tailscale IP>:47210`），重新扫码；有公网服务器的也可以用 frp 转发端口 47210。

## 服务器 / 没有桌面的机器

在要用的机器上运行一条命令，装好后台服务（不需要 root 或管理员权限，不开端口，下载后会按 `SHA256SUMS.txt` 校验）：

```bash
# Linux（x64、arm64）和 macOS（Apple Silicon）
curl -fsSL https://github.com/iris-Neko/RemoteNekoAgent-releases/releases/latest/download/install.sh | sh
```

```powershell
# Windows（PowerShell）
irm https://github.com/iris-Neko/RemoteNekoAgent-releases/releases/latest/download/install.ps1 | iex
```

装好后运行 `~/.rna/bin/rna up`：它会启动服务、设成开机自启、允许局域网访问，并在终端里打印配对二维码和链接。手机扫码；电脑把链接粘贴到 Add a machine 最上面的输入框。二维码和链接相当于这台机器的密码，不要发给别人。桌面端的 Add a machine → Set up a new machine 里也能复制这两条命令。

已经能用 ssh 登录的机器，也可以不装：桌面端 Add a machine → Connect over SSH，没有 RNA 的话它会提示直接装上。

部分精简的 Linux（比如 Docker 里的 Debian、Ubuntu、Fedora 最小镜像）缺 `libatomic`，安装脚本会提示先装上（`apt install libatomic1` / `dnf install libatomic`）。Alpine（musl）暂不支持。

## 更新

桌面端和手机端会自己检查新版本，后台服务可以在 App 里一键更新，也可以运行 `rna update`。
