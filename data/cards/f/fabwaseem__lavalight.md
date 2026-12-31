# fabwaseem/lavalight

⭐ 4 · Rust · MIT · 推送 2026-12-15 · [GitHub](https://github.com/fabwaseem/lavalight) · 个人维护

**在 NVIDIA Blackwell GPU 上安装运行调优 Basalt 推理引擎的桌面应用与 CLI**

非官方的桌面应用与 CLI，为本地安装、运行和配置 Basalt 推理引擎提供一站式流程：检查 GPU/驱动/内存/磁盘、安装引擎与 Python 运行时、按硬件下载模型；提供 Playground 聊天（含图像输入、温度与思考力度调节、速度测试）、模型目录与断点续传下载、参数设置与校验、一键接入 OpenCode 等编程工具。自动更新带签名校验与回滚。要求 RTX 50 系列 GPU，Windows/Linux x64。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 安装流程覆盖硬件检查、引擎安装、模型下载与启动
- Playground 支持聊天、图像输入与每回复速度/首 token 时间显示
- App 内全部功能均有对应 CLI 命令
- 自动更新含签名校验与 Basalt 版本回滚

## 适用场景

- 在 RTX 50 系 GPU 上本地运行 LLM 推理服务
- 以图形界面管理 Basalt 引擎与模型文件
- 把本地推理端点接入 Claude Code、Aider 等编程工具

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  A desktop app and CLI that installs, runs and tunes the Basalt inference engine on your own NVIDIA Blackwell GPU.
> L38: - **Setup.** Checks your GPU, driver, memory and disk. Installs Basalt from its signed release archives, adds cuBLA
> L43: - **Connect apps.** One-click setup for OpenCode (your config is backed up first), plus ready-to-copy snippets for 

## 星数曲线

```mermaid
xychart-beta
    title "fabwaseem/lavalight 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-21 3 → 2026-12-31 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `35a83014cc74` · [字段定义](../../DATASET.md)*
