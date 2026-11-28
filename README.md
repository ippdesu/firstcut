# firstcut — 本地照片初筛与复核工具

用 Rust 编写的本地照片初筛评分与复核工具：支持单目录（`JPG + RAW` 同目录或子目录）与**双目录/双卡直连**（独立的 JPG 目录 + RAW 目录，兼容索尼 `.arw`、尼康 `.nef`/`.nrw`、佳能 `.cr2`/`.cr3`/`.crw`、松下 `.rw2`、富士 `.raf` 及 `.dng`/`.orf`/`.pef`），对 JPG 做**五维评分**（清晰度 / 曝光 / 噪点 / 构图 / 美学）与**连拍姿态去重**，提供本地 Web 复核界面，并输出 **CSV 报告** 与 **Lightroom XMP 星级侧车**。全程本地运行，照片不上传、不删改原片，Web UI 也不向源照片目录/存储卡写入任何状态文件。

**v1.5.0** 支持直接从单卡或 JPG/RAW 双卡选片。即使还没跑评分，也能给照片打星、标记留用，再把选中的 JPG、配对 RAW 和星级侧车一起导出。分析和直方图使用 SDR JPEG。[Windows x64 下载](https://github.com/ippdesu/firstcut/releases/tag/v1.5.0) · [Linux amd64 / arm64 镜像](https://github.com/ippdesu/firstcut/pkgs/container/firstcut) · [版本说明与升级指南](docs/RELEASE_NOTES.md)

## 文档导航

| 文档 | 内容 |
|---|---|
| [设计文档](docs/DESIGN.md) | 现行架构、四层数据模型、评分/缓存/配置约定、安全边界与后续计划 |
| [版本说明](docs/RELEASE_NOTES.md) | 面向用户的各版本变更记录 |
| [安全政策](SECURITY.md) | 安全支持版本与私密漏洞报告渠道 |
| [文档总索引](docs/README.md) | 现行文档与历史归档维护规范 |
| [历史与过期评审归档](docs/history/README.md) | 历次代码评审、早期里程碑、历史决策与已停止的 darktable 研究 |

---

## 核心架构概览

```text
扫描 / EXIF / JPG+RAW 配对 (scan)
        ↓  [cap-std 安全目录句柄边界: storage]
增量分析缓存匹配 (cache.sqlite, CACHE_VERSION = 15)
        ↓  未命中时
JPEG 解码 + 像素指标 (decode / metrics) + ONNX AI 推理 (ai: SCRFD / YOLOv8-pose / CLIPIQA+)
        ↓
统一结果合成 (selection / dedup / decision: 当前权重、相对星级、连拍簇、人工决定覆盖)
        ↓
CSV 报告 / XMP 侧车 / 非破坏导出 (output / export)  &  本地 Web 复核台 (review: axum + 内嵌前端)
```

- **四层数据分离与零写入源目录**：原始照片/存储卡（只读资产）→ 可重建分析缓存（`cache.sqlite`）→ 运行期算法建议（`selection` 共用逻辑）→ 持久化人工决定（`decisions.sqlite`，重评分不覆盖）。所有运行态数据统一存放在本机应用数据目录（Windows 默认 `%LOCALAPPDATA%\firstcut\workspaces\<工作区ID>\`，Linux 默认 `${XDG_DATA_HOME:-$HOME/.local/share}/firstcut/workspaces/<工作区ID>/`，可通过 `FIRSTCUT_DATA_DIR` 覆盖）；单目录模式下首次打开会自动只读导入旧版 `<照片目录>/.firstcut/` 历史数据。
- **UI 与 CLI 统一**：同一工作区（单目录或 `--raw-dir` 双目录）共用本地数据目录下的缓存、配置、报告与 RAW 关联偏好，避免切换入口导致数据不一致。
- 详细架构约定、算法细节与安全设计见 [`docs/DESIGN.md`](docs/DESIGN.md)。

---

## 快速开始

### 方式一：Windows 双击启动复核 UI（推荐）

从 [GitHub Releases](https://github.com/ippdesu/firstcut/releases) 下载发行包，双击 `firstcut-ui.exe`：

1. **Web 欢迎入口与工作区选择**：
   - 双击 `firstcut-ui.exe` 直接在浏览器打开本地 Web 欢迎页（不再前置阻塞弹窗），支持**单目录模式**与**双卡/双目录模式**（分别选择 JPG 目录与 RAW 目录），并展示最多 10 个**最近工作区**及可用性状态。
   - 默认递归扫描所选目录，并跳过名为 `Processed/` 的输出子目录及含 `.firstcut-export` 标记的导出目录（要浏览成片可直接选择 `Processed/` 本身；建议不要把成片散放在活动根目录顶层）。
2. **模型目录**：发行包不含 AI 模型（见下方[模型准备](#模型准备一次性)）。请将模型放到 `firstcut-ui.exe` 同级的 `models/` 目录（开发环境下启动器也会自动向上查找仓库根目录的 `models/`）。
3. **浏览、复核与导出**：
   - 浏览器自动打开并登录，立即展示扫描阶段与进度；未找到已有评分时，可切回欢迎页重选或先以未评分状态浏览，再通过侧栏**“重新评分”**触发跑批。
   - 在灯箱按 `P` 留用、`X` 剔除、`U` 恢复未定，按 `1–5` 打星。要只复制留用照片，在「导出筛选结果」中选「仅导出全部『留用』照片」，先看预览再导出。
   - 侧栏可以切换工作区。单目录模式可开关「关联同名 RAW 照片」，偏好由 UI 与 CLI 共用。双目录模式始终配对指定 RAW 目录。
   - 双目录模式下导出默认指向本机独立目标目录（记住上次导出路径，阻止写入源卡根目录/上级目录），并在内存中将最新人工星级合并进导出的 XMP 侧车。
   - 页面右上角提供**“重启服务”**（重载配置与快照）和**“退出程序”**（释放 `8787` 端口）；评分运行中会拒绝这两项操作。仅关闭浏览器标签页不会退出服务，再次双击 `firstcut-ui.exe` 可重新打开运行中的页面。

### 方式二：命令行（CLI）

```bash
# 1. 仅扫描建索引（EXIF + JPG/RAW 配对，不评分；支持 --raw-dir 双目录）
pic_process scan <照片目录>
pic_process scan <JPG目录> --raw-dir <RAW目录>

# 2. 五维评分 + 连拍去重（增量缓存，状态写入本机数据目录）
pic_process score <照片目录>
pic_process score <JPG目录> --raw-dir <RAW目录>

# 3. 单目录 CLI 评分并导出 Lightroom XMP 星级侧车（双目录模式请通过 export 导出 XMP）
pic_process score <照片目录> --xmp

# 4. 启动本地 Web 复核界面（默认监听 http://127.0.0.1:8787，终端 Ctrl+C 退出）
pic_process review <照片目录>
pic_process review <JPG目录> --raw-dir <RAW目录> --port 9000 --config stage.toml

# 5. 将筛选命中的 JPG/RAW/XMP 非破坏性复制到目标目录（默认按 JPG/ + RAW/ 分开；双目录需指定绝对路径）
pic_process export <照片目录> --min-stars 4 --keep-only --to Selected
pic_process export <照片目录> --picked --to Selected --dry-run
pic_process export <JPG目录> --raw-dir <RAW目录> --min-stars 4 --to D:\Export\Selected
pic_process export <照片目录> --stars 4,5 --keep-only --layout flat --dry-run

# 6. 生成评分配置模板或场景预设（portrait / stage / highkey / sports / lowlight）
pic_process config-template
pic_process config-template --preset stage -o stage.toml

# 7. 辅助工具
pic_process-gallery <工作区目录>/report.csv --photo-root <照片目录>   # 从工作区报告生成联系表
pic_process-tune <照片目录>                            # 导出原始指标（默认 <照片目录>/.firstcut/metrics.csv）
```

常用 `score` 选项：
- `--xmp`：写出 `<stem>.xmp` 侧车（默认仅写 `xmp:Rating`、`firstcut:*` 与信息字段 `firstcut:suggestedEV`，不触碰 Adobe `crs:*` 开发参数）
- `--xmp-exposure`：配合 `--xmp` 显式将建议曝光写入 Adobe `crs:Exposure2012`（亦可在配置中设 `[metric] exposure_write_crs = true`）；绝不覆盖或删除侧车中已有的 Lightroom 人工曝光
- `-k <N>`：每个连拍保留单元（姿态簇 / dHash 子簇）保留前 N 张（默认读取 `[dedup] keep_k = 3`）
- `--config <file>`：指定评分配置 TOML（默认自动读取本机工作区状态目录的 `config.toml`）
- `--cache <file>` / `--no-cache`：指定旧版/自定义缓存路径，或禁用缓存
- `--no-ai`：跳过 AI 推理，仅跑纯像素模式
- `--raw-csv`：输出不做表格公式转义的原始 CSV（仅限脚本读取，勿直接用电子表格打开不可信来源）
- `--gpu`：实验性 DirectML GPU 推理（需 `--features gpu` 构建；历史实测无显著加速）

常用 `export` 选项：
- `--to <路径>`：导出目标；相对路径写入 `<照片目录>/<路径>`（默认 `Selected`），绝对路径写入该外部目录
- `--min-stars <1-5>` / `--stars <如 4,5>`：按有效星级筛选（两者互斥）
- `--keep-only`：保留全部非连拍单张 + 连拍组中有效保留（含人工覆盖）的帧；`--faces` 仅导出有人脸的照片
- `--picked` / `--flag <all|pick|exclude_reject|reject|unflagged>`：按人工选片标记筛选（`--picked` 等价 `--flag pick`，两者互斥）
- `--layout <split|flat|tree>`：目录布局——默认 `split`（`JPG/` + `RAW/` 双目录各附带 XMP），可选 `flat`（扁平化）或 `tree`（保持原目录结构）
- `--no-jpg` / `--no-raw` / `--no-xmp`：按需关闭对应类型；`--xmp-exposure` 仅为新生成 XMP 附带建议曝光；`--dry-run` 仅预览不写盘

> **访问凭据与链接**：复核链接自带自动登录凭据；使用 `--no-browser` 时请复制终端输出的完整链接（勿分享含凭据的链接）。直接访问不带凭据的地址需手动输入凭据或复用已有会话。

### 方式三：Linux / macOS（Docker 容器）

Apple Silicon 用户可通过 Docker Desktop 运行 `linux/arm64` 镜像，Intel/AMD 机器使用 `linux/amd64`。Docker 会自动选择架构。使用本版本的 [compose.yaml](compose.yaml) 和 [.env.example](.env.example) 配置相册与持久化目录。

1. 复制 `.env.example` 为 `.env`，生成随机访问凭据（`openssl rand -hex 32`）并填写路径（`DATA_DIR` 用于持久化保存缓存、人工决定与配置，跨 `docker compose down` 保留，且按 `PHOTO_DIR` 自动隔离不同相册）：

```dotenv
PHOTO_DIR=/Users/你的用户名/Pictures/活动目录
DATA_DIR=/Users/你的用户名/firstcut-data
MODEL_DIR=/Users/你的用户名/firstcut-models
FIRSTCUT_IMAGE=ghcr.io/ippdesu/firstcut:1.5.0
FIRSTCUT_ACCESS_TOKEN=<随机生成的 32-128 位凭据>
```

2. 提前创建 `DATA_DIR`，映射当前用户权限并启动容器：

```bash
mkdir -p /Users/你的用户名/firstcut-data
export FIRSTCUT_UID="$(id -u)"
export FIRSTCUT_GID="$(id -g)"
docker compose pull
docker compose up -d
```

3. 打开 <http://127.0.0.1:8787> 输入 `FIRSTCUT_ACCESS_TOKEN` 登录；使用完毕后运行 `docker compose down`（状态保留在宿主机 `DATA_DIR`）。

- 容器默认只映射宿主机回环地址 `127.0.0.1:8787`，`DATA_DIR` 挂载到 `/app/data`（`FIRSTCUT_DATA_DIR=/app/data`，并通过 `FIRSTCUT_WORKSPACE_KEY=${PHOTO_DIR}` 按宿主机相册路径隔离），`MODEL_DIR` 只读挂载到 `/app/models`，`PHOTO_DIR` 挂载到 `/photos`（仅在使用容器内相册子目录导出或 CLI `--xmp` 时写入）。
- 直接运行 CLI 并使用 `--bind 0.0.0.0` 时，必须提供 `FIRSTCUT_ACCESS_TOKEN`；若经端口映射或反向代理暴露，请配置 `FIRSTCUT_PUBLIC_URL`（非本机地址须使用 HTTPS，且代理需保留外部 `Host` 与 `Origin`）。

---

## 模型准备（一次性）

`score` 完整模式需要 `models/` 目录（或 `FIRSTCUT_MODEL_DIR` 指定目录）下的三个固定版本模型（已 gitignore，不随源码或 Release 分发）：

| 文件 | 来源 | 大小 |
|---|---|---|
| `clipiqa_model.onnx` + `clipiqa_model.onnx.data` | [86Cao/IQA-ONNX-Models 固定版本](https://huggingface.co/86Cao/IQA-ONNX-Models/tree/2e32ab1ad40c592da9d199f4c7fb8a2383bbae94)（保留原文件名） | ~153 MB |
| `scrfd_10g_bnkps.onnx` | [RuteNL 的 10g_bnkps.onnx](https://huggingface.co/RuteNL/SCRFD-face-detection-ONNX/blob/3d9a1b3bc9f8a50635817929118fb9184f5bc30b/10g_bnkps.onnx)（下载后改成左侧文件名） | 16.9 MB |
| `yolov8n_pose.onnx` | [Xenova 的 onnx/model.onnx](https://huggingface.co/Xenova/yolov8n-pose/blob/da4224085e2f6ce4c9ff9b670e28765194619db2/onnx/model.onnx)（下载后改成左侧文件名） | 13.5 MB |

推理前会核对上述固定版本的 **SHA‑256**。模型缺失或校验失败时，`score` 会提示并降级为纯像素评分；CSV 的 `analysis_mode` 列会标明 `ai` 或 `pixel`，两者在缓存中严格隔离。

---

## 评分、预设与连拍去重

### 五维评分（默认权重总和 1.0）

| 维度 | 默认权重 | 核心方法 |
|---|---|---|
| 清晰度 | 0.30 | 主体感知三层链路：SCRFD 人脸区域 reblur P80 → 无主体脸时 YOLOv8-pose 头部区域 → 无主体则 50 中性下限；与全局 Tenengrad 取高者 |
| 曝光 | 0.25 | 过曝/欠曝像素比例惩罚 + **EV 容差带**（默认 ±1 EV 满分，-4 / +2 EV 归零）；有主体脸时做向中灰方向单向修正 |
| 噪点 | 0.15 | 暗部 8×8 块标准差 P15 + ISO 容忍度曲线 `k = 3.0·(1 + 0.3·log10(iso/100))` |
| 构图 | 0.15 | SCRFD 主体脸（高度 ≥ 4%）三分法位置、占比（8%–30% 理想）与多人降权；无人脸给中性 60 |
| 美学 | 0.15 | CLIPIQA+（224×224，sigmoid × 100） |

### 内置场景预设

通过 `pic_process config-template --preset <名称>` 生成，或在复核界面直接编辑工作区评分配置（保存于本机工作区状态目录的 `config.toml`）：

| 预设 | 适用场景 | 主要调整 |
|---|---|---|
| `portrait` | 人像 / 漫展 / 棚拍 | 等同内置默认值 |
| `stage` | 舞台演出 / 暗厅 / live | 曝光权重 0.20、暗侧容差放宽至 -2 EV、构图权重 0.20 |
| `highkey` | 白背景 / 白裙 / 雪景 | 目标亮度 150、亮侧容差放宽至 +3 EV |
| `sports` | 运动 / 打鸟 / 飞机 | 清晰度权重 0.45 且更严格、构图权重 0.05、关闭主体感知曝光 |
| `lowlight` | 夜景 / 暗光室内 | 目标亮度 110、暗侧容差 -5 EV、噪点更宽容、美学权重 0.20 |

> **配置校验与缓存规则**：配置采用 **fail-fast** 校验（文件缺失、未知字段、权重和偏离 `1.0 ± 0.05`、NaN/越界或容差带顺序错误均直接报错）。修改**权重/星级阈值/连拍参数**不会触发重解码和 AI 重算，仅重新合成总分与星级；修改**曲线参数**、分析模式或模型来源时自动失效并重算。

### 星级分档与连拍去重

- **相对星级（默认 `star_mode = "relative"`）**：按批次内排名给星——5★ 前 10%、4★ 10%–30%、3★ 30%–65%、2★ 65%–90%、1★ 后 10%（同分并列取平均位次；建议整场活动一次评分，跨批次比较请看 `total_score`）。可切 `star_mode = "absolute"`（默认阈值 75/60/45/30）。
- **人工决定优先。** 星级、选片标记与连拍保留决定分别保存在本机工作区，重评分后仍然有效。`--picked` 导出人工留用的照片，`--keep-only` 按有效连拍保留结果筛选并包含非连拍单张。CSV 记录三态选片标记，XMP 交接星级和可用的评分、连拍信息。
- **自适应连拍去重**：按 EXIF 时间 ≤ 2s 分连拍组 → dHash 汉明距离 ≤ 10 分近似子簇 → SCRFD 五关键点 10 维姿态描述子聚类（阈值 0.25）→ 每姿势簇保留 top-3（单组上限 20）。可在 `[dedup]` 关闭 `adaptive_keep` 回退纯 dHash 模式。`burst_keep` 仅为建议或人工标记，工具永不删除文件。

---

## 本地复核界面（`review`）

- **筛选与批量标记。** 首页默认每个连拍组显示一张代表帧。批量留用、清除、剔除和「按当前左侧筛选」导出都作用于筛选命中的全部照片，包括其他页和被聚合折叠的帧。单张选片标记可在卡片或灯箱中修改，每次成功保存后都能从本机工作区恢复。
- **1:1 原图灯箱与连拍并排对比**：按需流式直读原图并使用有界内存 LRU 预加载同组/邻近原图，支持滚轮缩放、拖拽平移（屏蔽浏览器原生拖拽与文本选中干扰）、双击复位、循环 `←/→` 切换（可在灯箱顶部工具栏与界面设置切换「跨组切换 / 锁定连拍组」，偏好保存在 `localStorage`）、底部同组胶片条与当前筛选排序保持一致、缩放百分比与带单位 EXIF（`f/`、`s`、`mm`）；支持勾选同组 2–4 张**同步缩放平移**对比合焦，并在灯箱顶部与并排窗格直接切换选片标记（快捷键 `P` 留用 / `X` 剔除 / `U` 取消标记）。侧栏排序支持总分、拍摄时间（新→旧 / 旧→新）与文件名（A→Z / Z→A）。
- **RGBW 直方图**：可拖动悬浮面板，支持 W/R/G/B 通道独立开关，基于解码后 SDR JPEG 做网格抽样（默认 10%，可在设置中调为 1%–25%，仅内存缓存）。
- **评分解释与场景反馈**：展示活动照片的五维子分、实际权重与贡献；支持记录真实场景纠正与备注至本机工作区状态目录的 `scene-feedback.jsonl`。
- **界面内改星、跑批、调参与导出**：灯箱内 `1–5` 快捷改星并即时保存在本机（未评分照片也可直接打星，导出时自动合并或生成 `xmp:Rating` 侧车）；侧栏一键重评分与表单化调参；支持**“导出筛选结果”弹窗**（可切换按当前筛选或一键仅导出全部「留用」照片，导出前预览张数/体积/磁盘余量/重名改名，支持增量跳过、保护 PS/ACR 已编辑 XMP、中途取消，Windows 桌面端支持原生选目录与完成后一键打开导出文件夹）。

---

## 输出与状态文件布局

除按需导出的 `<stem>.xmp` 侧车（供 Lightroom / Camera Raw / darktable 读取）外，所有 firstcut 状态默认集中存放在本机应用数据目录（Windows 为 `%LOCALAPPDATA%\firstcut\workspaces\<工作区ID>\`，Unix 为 `${XDG_DATA_HOME:-$HOME/.local/share}/firstcut/workspaces/<工作区ID>/`，可通过 `FIRSTCUT_DATA_DIR` 覆盖）：

| 路径 | 说明 |
|---|---|
| `cache.sqlite` | 可重建的分析缓存（删除后可重算） |
| `decisions.sqlite` | 人工星级、选片标记（留用／未定／剔除）及人工连拍覆盖。按照片内容指纹校验，兼容旧版 `burst-overrides.json` |
| `scene-feedback.jsonl` | 场景标注与备注记录（上限 16 MiB） |
| `config.toml` / `ui-preferences.json` | 工作区评分配置与 UI 偏好 |
| `report.csv` / `scan-report.csv` | 当前工作区的评分和扫描报告。独立工具 `pic_process-tune` 默认将调参报告写到照片目录的 `.firstcut/metrics.csv`，可用 `-o` 指定其他位置 |
| `thumbs/v2/` | 有界缩略图缓存（8192 槽，每槽上限 64 KiB） |
| `review.log` | 任务时间日志（严格限制单文件 256 KiB） |
| `<导出目录>/.firstcut-export` | 导出清单与防重扫标记（上级相册扫描时自动跳过该导出子树；记录已导文件指纹以支持增量跳过和保护 PS/ACR 修改过的 XMP） |
| `<导出目录或CLI照片旁>/<stem>.xmp` | 默认写 `xmp:Rating`、`firstcut:*` 子分/连拍与 `firstcut:suggestedEV`；仅显式开启 `--xmp-exposure` / `exposure_write_crs = true` 或 UI 对应选项时，才为尚无曝光参数的侧车附加 `crs:Exposure2012`（含 `crs:HasSettings`）；不覆盖他人侧车，绝不覆盖或删除已有 Adobe 人工曝光，并兼容属性规范化写法 |

> **安全边界**：程序拒绝通过符号链接或 Windows 重解析点读写相册状态，并拒绝读取带未关闭旁路日志的异常 SQLite 数据库（保留原件不破坏）。正常关闭的旧版评分库和决定库可直接继续使用。

<details>
<summary>查看 CSV 报告完整列说明</summary>

| 列 | 含义 |
|---|---|
| `path, filename, extension, is_raw, has_pair` | 文件路径标识与 JPG/RAW 配对状态 |
| `date_time_original` | EXIF 拍摄时间（连拍聚类依据） |
| `camera_make, camera_model, lens_model` | 相机与镜头型号 |
| `iso, f_number, shutter_speed, focal_length` | 曝光参数 |
| `sharpness_score, exposure_score, noise_score, composition_score, aesthetic_score` | 五维子分（0–100） |
| `total_score` | 加权总分（0–100，同配置下跨批次可比） |
| `stars` | 最终星级 1–5（人工决定优先） |
| `rating_source` | `algorithm`（算法建议）或 `manual`（人工星级） |
| `analysis_mode` | `ai`（完整模型）或 `pixel`（纯像素/降级） |
| `faces` | SCRFD 检测到的人脸数 |
| `analysis_ok` | 分析数据是否可用（解码失败或无配对 RAW 为 `false`） |
| `burst_group, burst_size, burst_rank, burst_keep, burst_pose` | 连拍组号、保留单元张数、单元内排名、建议保留标记、姿态簇号 |
| `curation_flag` | 人工三态选片标记（`pick` 留用 / `reject` 剔除 / 空串未定） |

</details>

---

## 源码构建、目录结构与测试

### 从源码构建

```bash
cargo build --release
# 可选：实验性 DirectML GPU 推理（score --gpu）
cargo build --release --features gpu
```

产物位于 `target/release/`（Windows 加 `.exe`；ONNX Runtime 静态链接，Windows 依赖系统 DirectML 与 Visual C++ 运行时）：

| 二进制 | 用途 | 是否进入 Release |
|---|---|---|
| `pic_process` | 主命令行工具（`scan` / `score` / `export` / `config-template` / `review`） | 是 |
| `firstcut-ui` | Windows 无控制台双击启动器 | 是 |
| `pic_process-gallery` | 静态 HTML 联系表生成器 | 是 |
| `pic_process-tune` | 原始指标 CSV 导出（调参用） | 是 |
| `pic_process-debug-pose` / `-scrfd` / `-exposure` / `-probe` | 模型与像素指标诊断工具 | 按需源码构建 |

### 源码目录结构

```text
src/
├── main.rs            # CLI 入口（scan / score / export / config-template / review）
├── lib.rs             # 库模块导出
├── workspace.rs       # 工作区身份、单/双目录源、本机状态目录与最近工作区管理
├── storage.rs         # 基于 cap-std 的安全目录/文件访问与防链接逃逸边界
├── scan.rs            # 目录扫描、EXIF 解析与多品牌 JPG/RAW 配对
├── decode.rs          # JPEG 快速解码（box 降采样）、EXIF 方向与灰度安全路径
├── score.rs           # 并行评分管线与 CLI/UI 共用跑批入口
├── config.rs          # 配置加载、严格校验、指纹计算与内置场景预设
├── cache.rs           # SQLite 增量分析缓存（CACHE_VERSION = 15）
├── dedup.rs           # 连拍时间分组、dHash 子簇与 SCRFD 姿态聚类
├── decision.rs        # 统一人工决定库（人工星级、三态选片标记、连拍保留覆盖与内容指纹校验）
├── selection.rs       # CLI / review / export 共用的总分、星级、选片标记与连拍结果合成
├── export.rs          # 非破坏增量导出、XMP 合并与导出清单/冲突校验
├── metrics/           # sharpness / exposure / noise / composition
├── ai/                # CLIPIQA+ / SCRFD / YOLOv8-pose 推理与 SHA-256 校验
├── output/            # CSV（公式防护）与 XMP 侧车读写合并
├── review/            # 本地 Web 复核服务（axum）
│   ├── mod.rs         # HTTP 路由与服务生命周期
│   ├── access.rs      # 访问凭据兑换、会话与 Host/Origin 校验中间件
│   ├── snapshot.rs    # 快照构建与加载状态
│   ├── job.rs         # 后台跑批/导出互斥任务与 256 KiB 有界日志
│   ├── config_edit.rs # 保留注释的 TOML 配置编辑
│   ├── scene_feedback.rs # 场景反馈追加与大小上限保护
│   ├── thumb.rs       # 固定槽位缩略图缓存
│   └── assets/        # 内嵌前端（index.html + review.js）
└── bin/               # firstcut_ui / gallery / tune / debug_* / probe

presets/               # 5 份内置场景预设 TOML（编译进二进制）
docs/                  # 现行设计、版本说明与 history/ 历史归档
```

### 测试与 CI/Release 验证

```bash
cargo test --locked --all-targets
node --check src/review/assets/review.js

# 验证已构建的 Windows 发行程序（登录、原图、缩略图、重评分与落盘）
python .github/scripts/check-review.py --binary target/release/pic_process.exe
```

- **CI。** Windows x64 和 Linux amd64/arm64 运行 Rust 测试。Windows 还构建四个发行程序、审计内嵌依赖，并用合成照片验证复核与评分。双架构容器执行 Trivy 静态扫描。独立作业检查 RustSec 公告以及 Git 中的照片和私有状态文件。[CI 工作流](.github/workflows/ci.yml)
- **Release（[`.github/workflows/release.yml`](.github/workflows/release.yml)）**：要求版本标签指向 `main` 上已通过 CI 与 CodeQL 的提交，核对 `Cargo.toml` 版本，发布带 GitHub 构建证明的 Windows 产物与双架构 GHCR 镜像。

### 历史性能参考（16 核机器实测）

- 119 张 33MP 冷缓存（含 AI）：约 **146 ms/张**；纯像素（`--no-ai`）约 **90 ms/张**。
- 1,447 张真实图库（88% 连拍）：冷跑 **2m55s**（~121 ms/张），增量全命中 **2.06s**。
- 实验性 `--gpu`（DirectML）：119 张 16.7s vs CPU 17.4s，无显著收益。

> 上述数据为历史样本与硬件实测参考，非跨设备保证；直方图抽样开销估算见 [`docs/DESIGN.md`](docs/DESIGN.md#71-直方图与性能边界)。

---

## 后续方向

目前三态选片标记（留用/剔除/未定）、批量标记、未评分直接打星、非破坏导出、Web 欢迎入口与双目录/多品牌 RAW、以及灯箱连拍切换/缩放平移/邻近预加载体验优化已落地。当前优先推进：
1. 选片手感与人像工作流深化（一键 1:1 居中定焦人脸/眼睛查合焦、粘贴文件名清单反选 RAW、闭眼/表情废片过滤）。
2. 建立真实选片标注集，评估好片排除率与连拍最佳帧覆盖率。
3. 完成 Lightroom / Camera Raw 实际导入验证（JPG/RAW 配对、星级、导出目录布局与 `crs:Exposure2012` 效果）。

完整路线与未验收项见 [`docs/DESIGN.md`](docs/DESIGN.md#9-后续工作与未验收项)。
