# jaylfc/taOS

⭐ 641 · Python · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/jaylfc/taOS) · [官网](https://taOS.my) · 个人维护

**自托管 AI agent 平台：记忆/聊天/文件留在自有硬件**

自托管的 AI agent 平台，将闲置硬件组成分布式 AI 集群：提供浏览器端 Web 桌面（窗口管理器、43 个内置应用、109 个目录应用、47 个 MCP 插件）、17 种 agent 框架接入、含 120 份清单的本地模型目录及 167k+ HuggingFace 模型检索。核心机制是 taOSmd 记忆系统（知识图谱+混合检索），通过 HTTP API 供任意框架读写，框架可替换而历史、通道、LoRA 适配器保留。当前为 beta，部分安装清单未经实测，原生桌面版尚未可安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 框架无关的 taOSmd 记忆系统，支持任意框架经 HTTP API 读写
- 跨设备自动组网的分布式 AI 集群，支持 Apple Silicon/NVIDIA/AMD/Rockchip NPU 等
- Web 桌面环境含 43 内置应用与 109 目录应用，手机端自动切换组件式主屏
- 本地模型目录 120 份清单，含 RK3588 NPU 与 Hailo-10H 变体

## 适用场景

- 用闲置的旧笔记本、树莓派或 SBC 搭建本地 AI agent 集群
- 让多个不同框架的 agent 在同一频道群聊协作
- 在完全离线环境运行个人 AI 助手并保留长期记忆
- 通过 Web 桌面一站式管理模型、文件与应用

## 场景标签

`Agent 记忆` `AI 助手` `推理引擎` · 领域:Agent 开发

## 证据(README 行号)

> L15: Self-hosted AI agent platform that runs on whatever hardware you have. An old laptop, a Raspberry Pi, a gaming PC, 
> L19: **Framework-agnostic by design.** taOS owns everything that matters: your agent's memory, files, communication chan
> L17: A full web desktop environment with 43 bundled apps, 109 catalog apps, 47 MCP plugins, 17 agent frameworks, a curat

## 星数曲线

```mermaid
xychart-beta
    title "jaylfc/taOS 星数(近 19 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 614 --> 643
    line [617, 616, 618, 619, 621, 623, 625, 626, 627, 630, 633, 635, 636, 637, 639, 640, 639, 641, 641]
```

2026-12-04 617 → 2027-01-02 641（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `8fea98158807` · [字段定义](../../DATASET.md)*
