# hufengjuexue/kairos

⭐ 3 · Kotlin · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/hufengjuexue/kairos) · [官网](https://github.com/hufengjuexue/kairos/releases) · 个人维护 · 中文 README

**安卓原生 AI 角色扮演客户端：时序记忆与提示缓存管理**

面向安卓用户的沉浸式 AI 角色扮演客户端，基于 Jetpack Compose 原生 UI（继承 RikkaHub）。核心机制：三模型协作（Chat、Embedding 粗召回、Decision/Rerank 精筛）管理长期记忆；前缀字节稳定以利用云厂商 Prompt Cache；`topics/*.md` 记忆文件与被截断对话经向量相似度按需注入末尾 USER 轮；SQLite 实体关系图带生命周期字段保留历史状态。兼容 SillyTavern V2/V3 PNG/JSON 角色卡与内嵌 Lorebook、正则脚本。发布形式为 APK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Chat×Embedding×Decision 三模型协作记忆管线
- 前缀字节稳定设计以最大化 Prompt Cache 命中
- SillyTavern V2/V3 PNG/JSON 角色卡与 Lorebook 导入
- MCP 工具、Agent Skills、PRoot/SSH 工作区与联网搜索

## 适用场景

- 在安卓手机上进行沉浸式 AI 角色扮演对话
- 导入 SillyTavern 角色卡并保留长期记忆连续性
- 长会话中降低云厂商 Prompt Cache 费用
- 把角色扮演客户端扩展为轻量 Agent 工作流

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7: ### Android-Native Immersive AI Roleplay Client
> L39: * Direct connection to modern frontier providers (Anthropic, Google, OpenAI, DeepSeek, Grok, and OpenAI-compatible 

## 星数曲线

```mermaid
xychart-beta
    title "hufengjuexue/kairos 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-07"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-06 3 → 2026-12-07 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `5fd34a6dcc49` · [字段定义](../../DATASET.md)*
