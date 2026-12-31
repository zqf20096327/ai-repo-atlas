# muzhou07/DroidAgent

⭐ 9 · Kotlin · MIT · 推送 2026-12-19 · [GitHub](https://github.com/muzhou07/DroidAgent) · 个人维护 · 中文 README

**运行在 Android 手机上的开源 AI Agent 应用**

以 Kotlin 与 Jetpack Compose 原生实现的 Android AI Agent，用户在手机上通过对话让模型调用工具完成任务：内置 17 个工具覆盖文件读写、正则搜索、Shell 执行（含后台作业）、网页搜索抓取、任务清单与子代理，支持通过 MCP 协议接入外部工具服务器。协议兼容 OpenAI Chat Completions，可在设置中填入任意兼容端点。提供 Ask/Auto/只读三种权限模式与逐项工具审批，密钥经 Android Keystore 加密。需从源码构建 APK 安装，要求 Android 8.0+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 17 个内置工具：文件读写/搜索、Shell（后台作业）、网页搜索与抓取、todo、子代理
- MCP Streamable HTTP 客户端，外部工具以 mcp_<tool> 形式注册
- Ask/Auto/只读三种权限模式，审批面板展示命令与 diff
- OpenAI 兼容端点，支持 reasoning_content 与 reasoning_effort

## 适用场景

- 在手机上让 Agent 读写文件、跑命令完成批量处理任务
- 通过 MCP 接入自有工具服务器扩展 Agent 能力
- 接入本地局域网模型端点在离线环境运行 Agent

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9: DroidAgent is an open-source AI agent that runs natively on Android. It is built with Kotlin and Jetpack Compose, an
> L53: - Plan / Action modes: Plan only analyzes, reads, searches, and plans — write and shell tools are not registered at
> L223: 4. Describe the task in the composer; the agent calls tools and asks for approval as needed.

## 星数曲线

```mermaid
xychart-beta
    title "muzhou07/DroidAgent 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-12", "2026-12-17", "2026-12-30", "2026-12-31"]
    y-axis "stars" 4 --> 10
    line [5, 6, 7, 8, 9, 9]
```

2026-12-02 5 → 2026-12-31 9（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `71ede9dccd3f` · [字段定义](../../DATASET.md)*
