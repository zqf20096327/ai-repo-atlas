# jaylfc/taOS

⭐ 617 · Python · AGPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/jaylfc/taOS) · [官网](https://taOS.my) · 个人维护

**自托管 AI agent 平台：本地记忆、多框架群聊、Web 桌面**

自托管的 AI agent 平台，将自有硬件（旧笔记本、树莓派、SBC、x86 PC）组成分布式算力集群。核心组件包括框架无关的记忆系统 taOSmd（时序知识图谱+混合检索+重排，附 LongMemEval-S 评测数据）、跨 17 个 agent 框架的共享群聊通道、含 43 个内置应用与 109 个目录应用的 Web 桌面环境，以及覆盖 LLM/视觉/嵌入/音频/图像生成的本地模型目录与 HuggingFace 167k+ 模型检索。默认离线运行，云模型为可选接入。提供一行脚本安装与手动 pip 安装，当前为 Beta 阶段，桌面 GUI 部分流程仍在完善。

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

- 框架无关记忆系统 taOSmd，任何框架可经 HTTP API 读写
- 六个不同框架的 agent 在单一共享通道群聊，切换框架保留历史与配置
- Web 桌面环境含 43 内置应用、109 目录应用、47 MCP 插件
- 模型目录含 RK3588 NPU 与 Hailo-10H 变体，支持 Apple Silicon/NVIDIA/AMD 等

## 适用场景

- 在闲置硬件上搭建完全离线的个人 AI agent 平台
- 让不同框架的 agent 在同一频道协作并共享长期记忆
- 跨手机、平板、桌面统一管理 agent 与本地文件

## 场景标签

`Agent 框架` `Agent 记忆` `知识图谱` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L19: **Framework-agnostic by design.** taOS owns everything that matters: your agent's memory, files, communication chan
> L17: A full web desktop environment with 43 bundled apps, 109 catalog apps, 47 MCP plugins, 17 agent frameworks, a curat

## 星数曲线

```mermaid
xychart-beta
    title "jaylfc/taOS 星数(近 19 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 575 --> 620
    line [587, 588, 578, 605, 607, 608, 609, 611, 612, 609, 610, 609, 611, 613, 614, 615, 616, 617, 617]
```

2026-11-01 587 → 2026-12-04 617（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 low · 依据 README sha `29d24650ecfa` · [字段定义](../../DATASET.md)*
