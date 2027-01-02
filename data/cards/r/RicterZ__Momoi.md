# RicterZ/Momoi

⭐ 14 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/RicterZ/Momoi) · 个人维护

**在微信/QQ 私聊中长期陪伴、可语音通话的个人 Agent**

部署在个人可信环境中的陪伴型 Agent，通过 QQ（OneBot）、微信和网页聊天与单一主人对话。采用 Planner/Replyer/Workers 三角色架构：Planner 读写记忆并派发任务，Replyer 按 SOUL.md 人设生成消息，Workers 调用工具与 MCP 服务执行后台工作。记忆系统分长期、召回、场景化、反思四类，含日记式每日回顾与每周证据审核。支持 Goals 定时任务、Heartbeat 主动发起、QQ 实时语音通话、本地 Sherpa 或腾讯云 ASR。数据存于本地工作区并提供 Dashboard 查看。要求单主人部署，需自配模型端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Planner/Replyer/Workers 三角色协作，后台 Workers 调用工具与 MCP 服务
- 四类记忆加 Episodes，每日回顾、每周合并需主人审核
- 支持 QQ 实时语音通话（流式语音、可打断）与多气泡、表情图片回复
- 对话、记忆、Goals 全部存于本地工作区，Dashboard 可查看编辑

## 适用场景

- 在 QQ/微信上拥有一个能记住我的长期陪伴对话伙伴
- 让她通过语音消息和 QQ 语音通话与我交流
- 给她安排定时目标并让她主动找分享内容
- 把浏览、搜索等长任务交给她后台执行

## 场景标签

`聊天机器人` `语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: Momoi chats with you on QQ and WeChat, remembers what matters, gets things done
> L49: - **Planner** is Momoi's mind. She reads the conversation and her memories,
> L92: |Chat|QQ (OneBot), WeChat, and web chat with one owner; replies go back to the channel you used|

## 星数曲线

```mermaid
xychart-beta
    title "RicterZ/Momoi 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-17", "2026-12-24", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 15
    line [10, 11, 12, 13, 14, 14]
```

2026-12-04 10 → 2027-01-02 14（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `e569869bc607` · [字段定义](../../DATASET.md)*
