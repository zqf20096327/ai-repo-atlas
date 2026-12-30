# jaylfc/taOS

⭐ 640 · Python · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/jaylfc/taOS) · [官网](https://taOS.my) · 个人维护

**自托管 AI agent 平台：记忆/聊天/文件留在自有硬件，默认离线**

自托管的 AI agent 操作系统式平台，将旧笔记本、树莓派、SBC 等闲置硬件组成分布式 AI 集群。提供 Web 桌面环境（窗口管理器、43 个内置应用、109 目录应用、47 MCP 插件）、17 种 agent 框架的群聊、120 个本地模型清单及 HuggingFace 167k+ 模型检索。核心是 taOSmd 记忆系统：时序知识图 + 混合检索 + 重排序，任何框架经 HTTP API 读写。面向想在自有硬件上运行 AI 的个人用户。当前为 beta，桌面 GUI 部分流程仍在完善。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- taOSmd 框架无关记忆系统，LongMemEval-S 端到端 Judge 准确率 97.0%，可在 Orange Pi 5 Plus 上离线运行
- 17 种 agent 框架可替换执行引擎，切换时保留历史、连接、LoRA 与文件
- Web 桌面环境含 43 个内置应用、109 目录应用、47 MCP 插件与 120 个本地模型清单
- 跨自有设备自动组集群，支持 Apple Silicon (MLX)、NVIDIA、AMD、Rockchip NPU 等

## 适用场景

- 用闲置硬件和树莓派搭建完全离线的个人 AI 助手
- 让不同框架的多个 agent 在同一频道协作群聊
- 将本地文件与长期记忆接入 agent 且数据不出设备
- 手机/平板/桌面通过同一 Web 桌面访问自己的 AI 系统

## 场景标签

`AI 助手` `Agent 记忆` `模型量化` · 领域:Agent 开发

## 证据(README 行号)

> L15: Self-hosted AI agent platform that runs on whatever hardware you have. An old laptop, a Raspberry Pi, a gaming PC, 
> L19: **Framework-agnostic by design.** taOS owns everything that matters: your agent's memory, files, communication chan

## 星数曲线

```mermaid
xychart-beta
    title "jaylfc/taOS 星数(近 19 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 613 --> 642
    line [615, 616, 617, 616, 618, 619, 621, 623, 625, 626, 627, 630, 633, 635, 636, 637, 639, 640, 640]
```

2026-12-01 615 → 2026-12-30 640（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `a20c19246b9a` · [字段定义](../../DATASET.md)*
