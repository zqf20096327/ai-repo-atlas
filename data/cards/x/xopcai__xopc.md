# xopcai/xopc

⭐ 43 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/xopcai/xopc) · [官网](https://xopc.ai) · 个人维护 · 中文 README

**本地优先的个人 AI agent：记忆治理+任务交付+浏览器接管**

开源的本地优先个人 AI agent，桌面（Electron）、终端、移动端与 7 类消息渠道可用，核心状态存于 ~/.xopc/。内含 Agent Ada：管理可查证、可修正、删除受保护的用户记忆；支持带验收标准的多步任务委派、中途干预与结果核验；内置浏览器实时观看、审批与一键人工接管。可接入自有 API key 或本地模型，支持 Skills、MCP、50+ Local Apps。文件/语音/图像等能力需相应配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 用户记忆可溯源、可编辑、删除后有 tombstone 保护不被悄悄重学
- 任务委派带明确验收标准，可中途干预并检查实际产出文件
- 内置浏览器实时观看与一键人工接管（WebRTC/H.264）
- 本地优先：支持自有 API key 或本地模型（Ollama、LM Studio、vLLM）

## 适用场景

- 把整理资料、生成报告等多步工作委派给 agent 并核验结果
- 让 agent 操作浏览器同时保留随时人工接管的能力
- 在桌面与手机之间同步继续同一个 agent 会话
- 通过微信/飞书/钉钉等消息渠道远程指挥本地 agent

## 场景标签

`AI 助手` `浏览器自动化` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L6:  Your open-source, local-first personal AI agent for work and everyday life.
> L44: **Talk with Ada.** Ada is the personal Agent inside xopc; no separate installation is needed. Share your background
> L34: - **Local-first across every channel.** Core state stays on your machine under `~/.xopc/` with bring-your-own API k

## 星数曲线

```mermaid
xychart-beta
    title "xopcai/xopc 星数(近 5 点)"
    x-axis ["2026-11-19", "2026-11-22", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 39 --> 44
    line [40, 41, 42, 43, 43]
```

2026-11-19 40 → 2026-12-18 43（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `259b8ecfb6b2` · [字段定义](../../DATASET.md)*
