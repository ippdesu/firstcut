# firstcut 文档索引

本目录集中维护 firstcut 的现行架构设计、版本说明与历史归档文档。

## 现行文档

| 文档 | 职责 |
|---|---|
| [`../README.md`](../README.md) | 下载启动器、安装容器、首次选片、下载和放置模型、CLI 用法 |
| [`INSTALL_FOR_AI.md`](INSTALL_FOR_AI.md) | 给 AI 助手的安装、模型校验、启动验证及交接步骤 |
| [`DESIGN.md`](DESIGN.md) | 现行设计与实现约定，涵盖产品边界、数据模型、目录与缓存、评分与连拍、Web UI、安全模型和待验收项 |
| [`dev_note.md`](dev_note.md) | 下一轮开发计划、索尼对焦点调研、Windows UI 方案、验收办法和备选功能 |
| [`RELEASE_NOTES.md`](RELEASE_NOTES.md) | v1.5.0 的选片工作流、从 v1.4.x 升级的步骤，以及历次发行记录 |
| [`../SECURITY.md`](../SECURITY.md) | 安全支持版本范围与私密漏洞报告渠道 |

## 历史与过期评审归档（[`history/`](history/README.md)）

以下文档仅作背景追溯，**不代表现行架构或待办清单**：

| 文档 | 归档内容 |
|---|---|
| [`history/README.md`](history/README.md) | 归档说明、Git 历史找回命令与后续评审追加规则 |
| [`history/REVIEWS.md`](history/REVIEWS.md) | 历次代码评审记录（第 1–4 轮、GLM / Astra 评审）与 v1.3.0 / v1.4.1 维护审计 |
| [`history/MILESTONES_AND_DECISIONS.md`](history/MILESTONES_AND_DECISIONS.md) | 早期里程碑（M0–M9 / M-UI1）、模型选型证据、M6–M9 决策表与 UI 选型背景 |
| [`history/DARKTABLE_PHASE2_RESEARCH.md`](history/DARKTABLE_PHASE2_RESEARCH.md) | 已停止的 Phase 2 darktable 批量 RAW 开发研究档案（2026-09-18 停止） |

## 文档维护规范

- **单一真相源**：架构或行为变更同步更新 [`DESIGN.md`](DESIGN.md)，用法变更同步更新 [`../README.md`](../README.md)，发行变更同步更新 [`RELEASE_NOTES.md`](RELEASE_NOTES.md)。
- **评审统一归档**：阶段性代码评审或安全审计统一追加到 [`history/REVIEWS.md`](history/REVIEWS.md)，不再在仓库根目录散落新建独立评审文件。
- **隐私与本地文件**：私人照片、本地测试集、模型权重、访问凭据与本地对话记忆（如 `memory.md`、`p2_notes/`、`review/`、`.zcode/`）通过 `.gitignore` 排除，不进入公开文档与版本库。
