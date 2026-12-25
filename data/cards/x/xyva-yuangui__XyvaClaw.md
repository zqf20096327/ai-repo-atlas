# xyva-yuangui/XyvaClaw

⭐ 21 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/xyva-yuangui/XyvaClaw) · [官网](https://www.xyvaclaw.com) · 个人维护 · 中文 README

**个人/团队一键部署的自我进化 AI 助手平台**

基于 OpenClaw 运行时增强的 AI 助手平台，通过 bash 脚本一键安装并弹出 Web 图形配置向导。核心机制包括 V15 五阶段认知管道（意图分类、任务 DAG 分解、多步推理、质量自检）、四层记忆系统（WAL 协议、上下文压缩）、模型路由与三级 Fallback 容灾、54 个技能（内容创作、自动化、RAG、量化选股等），以及覆盖飞书/Lark 112 个源文件的深度集成。依赖至少一个 DeepSeek 或百炼 API Key，支持 macOS 与 Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- V15 五阶段认知管道：意图分类→任务分解→推理→质量门控→延迟监控
- 四层记忆系统含 WAL 先写后回协议与 128K 上下文压缩
- DeepSeek/Qwen/Kimi 三级 Fallback 容灾，支持自定义 OpenAI 兼容 Provider
- 54 个技能与飞书全 API 集成（112 个 TypeScript 源文件）

## 适用场景

- 在飞书/Lark 中部署企业或个人 AI 助手
- 通过对话完成邮件、定时任务、网页抓取等自动化
- 搭建本地 RAG 知识库与多平台内容创作流水线

## 场景标签

`AI 助手` `聊天机器人` `RAG` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L84: xyvaClaw 是基于 OpenClaw 运行时**深度增强**的 AI 助手平台。它不只是聊天机器人——通过 **V5 五阶段认知管道**，它能**理解意图、分解任务、结构化推理、质量自检**，再给出回答。
> L13: **一键部署 · 五阶段认知管道 · 54 技能 · 四层记忆系统 · 三级 API 容灾 · 自我进化**
> L295: |**操作系统**|macOS 12+ 或 Linux (Ubuntu 22+, Debian 12+, CentOS 8+)|

## 星数曲线

```mermaid
xychart-beta
    title "xyva-yuangui/XyvaClaw 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-26 21 → 2026-12-25 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `1bb48968aef8` · [字段定义](../../DATASET.md)*
