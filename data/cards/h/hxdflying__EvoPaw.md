# hxdflying/EvoPaw

⭐ 51 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/hxdflying/EvoPaw) · 个人维护 · 中文 README

**本地优先的飞书个人工作助手，基于文件式 Skills 生态**

通过飞书官方 WebSocket 长连接接入，将对话路由到多 provider 的 agent 运行时，通过 SKILL.md 文件夹扩展能力（文档解析、飞书操作、联网搜索、定时任务、投资工作流等）。内置三层记忆：bootstrap 文件、压缩会话上下文、pgvector 语义召回。支持语音消息经 DashScope Fun-ASR 转写后交给 Agent 处理。按路由键（私聊/群聊/话题）隔离会话，提供 Prometheus 指标、verbose 工具流式输出与本地测试 API。需配置飞书应用凭据运行，无数据库或 ASR key 时语义记忆降级但主流程继续。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 provider 运行时：claude_sdk、anthropic、dashscope 及任意 OpenAI 兼容 provider
- 文件式 Skills：放入 SKILL.md 即获得新能力
- 三层记忆：bootstrap 文件 + 压缩会话上下文 + pgvector 语义检索
- 语音输入输出：飞书音频经 Fun-ASR 转写后进入 Agent

## 适用场景

- 在飞书里让 AI 助手处理文档解析、搜索与定时任务
- 本地自托管个人助手，数据不出本机
- 将重复工作流固化为 SKILL.md 技能
- 基于飞书构建带长期记忆的群聊/私聊机器人

## 场景标签

`AI 助手` `Agent 记忆` `文档解析` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A local-first Feishu work assistant built around a file-based Skills ecosystem.
> L10: conversation through a multi-provider **agent runtime**, and grows new abilities
> L18: - 🔌 **Multi-provider runtime.** Built-in `claude_sdk`, `anthropic`, `dashscope`, plus any OpenAI-compatible provide

## 星数曲线

```mermaid
xychart-beta
    title "hxdflying/EvoPaw 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-26"]
    y-axis "stars" 50 --> 52
    line [51, 51]
```

2026-12-23 51 → 2026-12-26 51（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d2a87fe97e6d` · [字段定义](../../DATASET.md)*
