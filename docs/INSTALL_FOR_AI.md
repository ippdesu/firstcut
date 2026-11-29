# firstcut AI 助手安装指南

将本页交给能在用户电脑上运行终端命令的助手。用户可以说「请按此指南安装 firstcut，帮我打开复核界面。我需要人工选片／AI 评分。」仅有聊天能力时，给出对应平台的操作步骤，由用户在自己的电脑上执行。单独收到本文件时，可从项目首页读取配套的下载与配置示例。[firstcut 项目首页](https://github.com/ippdesu/firstcut)

## 1. 选择安装方式

| 用户电脑 | 安装方式 | 开始前检查 |
|---|---|---|
| Windows x64 | GitHub Release 的 `firstcut-ui.exe` | 用 PowerShell 的 `[System.Runtime.InteropServices.RuntimeInformation]::OSArchitecture` 核对系统架构，确定安装目录 |
| Apple Silicon Mac、Intel Mac | Docker Desktop | 在本机终端确认 `docker info` 和 `docker compose version` 可用 |
| Linux amd64 或 arm64 | Docker Engine 与 Compose 插件 | 检查 Docker 已启动并可由当前用户访问 |

本指南对应 `v1.5.0`。以发布页核对版本和附件名称，容器使用同版 Compose 配置和 `ghcr.io/ippdesu/firstcut:1.5.0`。识别到其他平台时，先向用户说明本版可用的发行方式。[GitHub 发布页](https://github.com/ippdesu/firstcut/releases/tag/v1.5.0)

人工选片和纯像素评分可直接启动。用户需要 AI 评分时再下载约 184 MB 的模型。Docker 还需要一个已存在的照片根目录和一个可写的持久化目录。Windows 用户可在打开浏览器后选择相册。先检查是否已有安装或正在运行的 firstcut，保留原有工作区数据。

## 2. Windows x64

1. 在用户自己的目录下准备 `firstcut/`，例如 `%USERPROFILE%\firstcut`。从发布页下载 `firstcut-ui.exe` 与 `SHA256SUMS.txt`，保存到该目录。用户需要命令行时，另外下载 `pic_process.exe`。已存在且哈希匹配的文件可以复用。
2. 在该目录运行下列 PowerShell，确认下载的启动器与发布清单匹配。CLI 如果也下载了，用同样的方式核对其对应行。

   ```powershell
   $firstcutExe = (Resolve-Path -LiteralPath '.\firstcut-ui.exe').Path
   $firstcutChecksumLines = @(Get-Content -LiteralPath '.\SHA256SUMS.txt' |
       Where-Object { $_ -match '^[0-9a-fA-F]{64}\s+firstcut-ui\.exe$' })
   if ($firstcutChecksumLines.Count -ne 1) { throw '校验清单中缺少唯一的启动器记录' }
   $firstcutExpectedHash = ($firstcutChecksumLines[0] -split '\s+')[0]
   if ((Get-FileHash -LiteralPath $firstcutExe -Algorithm SHA256).Hash -ine $firstcutExpectedHash) {
       throw '启动器的 SHA-256 与发布清单不符'
   }
   ```

3. 启动 `firstcut-ui.exe`，让用户在自动打开的欢迎页选目录。命令行启动可用 `Start-Process -FilePath $firstcutExe -WorkingDirectory (Split-Path -Parent $firstcutExe) -WindowStyle Hidden`。已有旧版服务时先用界面的「退出程序」结束它，再打开刚校验的版本。
4. 若 Windows 报缺少 Visual C++ 运行库，请用户安装 Microsoft 官方 x64 运行库后重试。[Microsoft Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist)

## 3. macOS / Linux

1. 以本机 Docker 为目标。Docker 不可用时，先指导用户安装并启动所需组件。[Docker Desktop for Mac](https://docs.docker.com/desktop/setup/install/mac-install/) · [Docker Engine](https://docs.docker.com/engine/install/) · [Compose 插件](https://docs.docker.com/compose/install/linux/)
2. 在新安装目录下载本版 `compose.yaml)，按 README 示例配置 `.env`。填写用户选择的绝对 `PHOTO_DIR`，创建 `DATA_DIR` 与 `MODEL_DIR`，用 `id -u` 和 `id -g` 设置容器用户。升级时沿用已有的照片根目录和持久化目录，以便继续读取旧工作区。[macOS / Linux 安装步骤](../README.md#macos-和-linux-安装)
3. 在本机用 `openssl rand -hex 32` 生成新的安装口令并写入新建的 `.env`。已有安装可沿用原口令。用 `docker compose config --quiet` 校验配置，运行 `docker compose up -d`，再用 `docker compose ps` 查看状态。保留 Compose 的 `127.0.0.1:8787` 宿主机绑定，口令只在本机浏览器输入。
4. 指引用户打开 [本机复核页面](http://127.0.0.1:8787/) 登录，确认选定相册出现。以后在同一安装目录运行 `docker compose down` 停止，`DATA_DIR` 保留缓存和人工决定。

## 4. 配置可选的 AI 模型

1. 从 README 的四条固定版本直链下载文件，按表格中的最终文件名保存。Windows 放在启动器同级的 `models/`，容器放在宿主机 `MODEL_DIR`，CLI 可指定 `FIRSTCUT_MODEL_DIR`。两个 CLIPIQA+ 文件必须在同一目录。[下载与目录结构](../README.md#ai-模型下载与放置)
2. 用所选发行标签的 `MODEL_FILES` 核对文件名、字节数和 SHA-256。Windows 使用 `Get-FileHash -Algorithm SHA256`，macOS 使用 `shasum -a 256`，Linux 使用 `sha256sum`。下载内容不完整或哈希不匹配时，从对应固定版本重试，并保留原先有效的文件。[v1.5.0 校验常量](https://github.com/ippdesu/firstcut/blob/v1.5.0/src/ai/mod.rs)
3. Windows 退出并重开启动器，让它找到模型目录。Docker 更改挂载路径后重新运行 `docker compose up -d`。用户想验证 AI 时，用一张可测试的 JPG 在界面取消「跳过 AI」并评分，核对任务日志与报告 `analysis_mode=ai`。已下载并校验与已完成 AI 推理是两个验证步骤。

## 5. 验证与交接

- 从本机请求 `http://127.0.0.1:8787/healthz`，期望正文为 `firstcut-review`。Windows PowerShell 可用 `(Invoke-WebRequest -Uri 'http://127.0.0.1:8787/healthz').Content`，macOS / Linux 可用 `curl -fsS http://127.0.0.1:8787/healthz`。随后检查浏览器确实显示欢迎页或选定工作区，并让用户确认能打开照片。
- 连不上时先检查 firstcut 进程或容器是否运行，确认 8787 由哪个程序监听。若 Docker 报挂载或写入错误，逐项检查照片目录、`DATA_DIR` 以及 `FIRSTCUT_UID` / `FIRSTCUT_GID`。若模型降级为纯像素，核对生效的模型目录、四个完整文件名和哈希。
- 交接时写清版本、安装位置、模型目录、浏览器地址和停止方式。根据实际验证结果说明应用已启动、模型已校验或 AI 评分已跑通。将真实照片、访问口令与 `.env` 留在用户本机。
