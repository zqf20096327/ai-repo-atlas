# cicikat/PresenceKit

⭐ 13 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/cicikat/PresenceKit) · 个人维护 · 中文 README

**单用户 AI 陪伴后端：人格、长期记忆、主动联系运行时**

后端形态的单用户 AI 陪伴运行时，集中管理人格、多层长期记忆、心情、工具调用、主动联系调度与隔离的 Dream 子系统；桌面与移动端仅作为瘦客户端渲染 UI 与传递消息。对话经 QQ（可选 NapCat/OneBot 11）、HTTP/WebSocket 通道进入统一对话门；记忆采用短期/中期/情景/身份/事件账本/向量库等并行分层，遗忘以降级而非物理删除实现；默认保守，MCP、硬件、截屏等能力默认关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多层并行记忆体系：短期窗口、中期压缩、情景、身份、事件账本、向量库
- 主动联系链路：调度器与传感器产生事实信号，经 autonomy 评估后由 talk_owner 出口发言
- 多预设模型路由：DeepSeek / OpenAI / Anthropic 兼容 / 本地，按 chat/probe/intent 等角色映射
- 隔离 Dream 运行时（D0–D10），与 Reality 写通路薄回写

## 适用场景

- 自托管一个有长期记忆和人格的 AI 陪伴角色
- 通过 QQ 或桌面/移动客户端与角色多通道对话
- 让角色基于传感器/日程信号主动发起联系
- 扩展工具与 MCP 集成做受限的 Agent 任务

## 场景标签

`Agent 记忆` `模型网关` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L5: A **single-user AI companion backend**. It owns persona, long-term memory, mood, tools, proactive contact, and an is
> L42: - HTTP + WebSocket (default `http://127.0.0.1:8080`) plus optional NapCat / OneBot 11 QQ.
> L90: - Multi-preset routing: DeepSeek / OpenAI Chat Completions / Responses / Anthropic-compatible / local. Profiles map

## 星数曲线

```mermaid
xychart-beta
    title "cicikat/PresenceKit 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-04", "2027-01-01"]
    y-axis "stars" 12 --> 15
    line [14, 13, 13]
```

2026-12-03 14 → 2027-01-01 13（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `2d4e17212c91` · [字段定义](../../DATASET.md)*
