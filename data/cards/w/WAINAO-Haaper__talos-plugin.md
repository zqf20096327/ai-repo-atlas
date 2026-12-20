# WAINAO-Haaper/talos-plugin

⭐ 30 · TypeScript · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/WAINAO-Haaper/talos-plugin) · 个人维护 · 中文 README

**给 Obsidian 用户的 AI 工作台插件：全库态势、多智能体对话与实时语音**

桌面端 Obsidian 原生插件，将 Vault 中的任务、项目、知识、收件箱等汇总为实时控制台，提供系统体检、收件分诊、知识图谱等视图。AI 部分包括多智能体对话工作台（支持 Claude、Codex、OhMyPi 及兼容 Anthropic/OpenAI 协议的 Direct API）、DeepSeek Harness 隔离工作区，以及「屈原」Qwen Realtime 语音助手（唤醒、监听、实时转写、只读工具）。提供 macOS 与 Windows 安装包，Windows 当前为 Plan-only 模式，不启动本机 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多智能体工作台：会话恢复、分叉、压缩、工具调用、MCP、Skills 与子智能体
- 屈原 Qwen Realtime 语音：唤醒、持续监听、实时转写与只读语音工具
- API 密钥仅写入 Obsidian SecretStorage，本机执行须通过 OS 级沙箱
- 八套视觉主题与事件驱动的实时 Vault 统计

## 适用场景

- 在 Obsidian 中集中管理任务、项目与收件箱并查看知识图谱
- 在笔记库内与多个 AI 智能体对话并执行审批流程
- 通过语音查询 Vault 状态与进度

## 场景标签

`多智能体` `语音 Agent` `知识库管理` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L5: TALOS 是一款桌面端 Obsidian 原生插件，将分散在 Vault 中的任务、项目、知识、收件箱、健康记录与发布状态汇总至统一实时控制台，并集成多智能体对话、审批治理与「屈原」实时语音。
> L38: - **多智能体工作台**：支持 Claude、Codex、OhMyPi、本机登录态和兼容 Anthropic / OpenAI 协议的 Direct API Provider；提供会话恢复、分叉、压缩、附件、工具调用、diff、
> L40: - **屈原 Qwen Realtime 语音**：支持语音唤醒、持续监听、实时转写、音频回复、文本只读查询和 TALOS Ball 状态舞台。

## 星数曲线

```mermaid
xychart-beta
    title "WAINAO-Haaper/talos-plugin 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-11-30", "2026-12-18", "2026-12-20"]
    y-axis "stars" 24 --> 31
    line [25, 26, 29, 30, 30]
```

2026-11-21 25 → 2026-12-20 30（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `81755ed4003c` · [字段定义](../../DATASET.md)*
