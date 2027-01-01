# Psycho051378/Pai_basalt_tray

⭐ 5 · C# · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Psycho051378/Pai_basalt_tray) · 个人维护

**给 Basalt-RTX40 本地 LLM 服务器做托盘管理与安装的工具**

非官方的跨平台系统托盘伴侣程序，面向使用 Basalt-RTX40 本地 LLM 服务器的用户。通过托盘图标或面板完成服务器启停、运行中切换模型、从 Hugging Face 下载模型包（HTTP Range 断点续传、SHA-256 校验）、从 GitHub Releases 更新服务器、编辑配置并调用 basalt config check 校验，实时查看 GPU/显存/内存/tok/s 指标与日志。内置首次运行向导，可下载服务器本体并用 uv sync 安装其 Python 依赖。基于 .NET 10 + Avalonia，自包含单文件，支持 9 种界面语言。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 托盘实时状态：启停/重启服务器、热切换模型、休眠唤醒
- 模型包从 Hugging Face 下载，支持断点续传与 SHA-256 校验
- 内置安装向导：下载 Basalt-RTX40、uv sync 安装服务器 Python 依赖
- 实时指标：GPU 利用率/温度/功耗、显存、内存、tok/s 与日志尾随

## 适用场景

- 在 Windows/Linux 桌面上集中管理 Basalt-RTX40 服务器与模型
- 首次部署 Basalt-RTX40 时由向导下载安装并配置依赖
- 运行中监控 GPU/显存占用与生成速度

## 场景标签

 · 领域:LLM 基础设施/本地部署管理工具

## 证据(README 行号)

> L3: A lightweight cross-platform system-tray companion for the **Basalt-RTX40** local LLM server (NVIDIA RTX 40-series).
> L5: Start and stop the server, switch the active model on the fly, install or remove model packs from Hugging Face, upda
> L114: - **Control API** — everything else goes through the Basalt HTTP API on `127.0.0.1:<port>`:

## 星数曲线

```mermaid
xychart-beta
    title "Psycho051378/Pai_basalt_tray 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-21 3 → 2027-01-01 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `4a3a28736f8f` · [字段定义](../../DATASET.md)*
