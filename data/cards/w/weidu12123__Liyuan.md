# weidu12123/Liyuan

⭐ 302 · TypeScript · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/weidu12123/Liyuan) · 个人维护 · 中文 README

**以 coding agent 原语驱动的 AI 角色扮演与长篇写作工作台**

Liyuan 将软件工程 agent 的原语（明文工作区、统一回合内核、版本回溯、按需技能、沙盒工具）移植到角色扮演与长篇创作：每张角色卡是独立明文工作区（profile/lore/story/memory 等目录），支持叙事压缩成故事摘要、状态台账追踪时间地点物品、按需 lorebook 检索、分支回滚与跨会话卡片记忆。兼容 Tavern/Character Card V2/V3 格式，数据以 JSON/Markdown 明文本地存储。需 Node.js ≥22 与 OpenAI 兼容 API key，本地或 Docker 部署，Web UI 访问 7620 端口。许可为 PolyForm Noncommercial，商用需授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 角色卡解包为明文工作区，复制文件夹即可跨机器迁移
- 叙事压缩与按需 lorebook 检索控制上下文膨胀
- 状态台账自动追踪剧情内时间、地点、物品与角色在场
- 兼容 Tavern/Character Card V2 & V3 格式与聊天记录

## 适用场景

- 和 AI 角色进行长篇互动式角色扮演
- 在同一工作区内切换角色扮演与 Agent 写作模式
- 自建角色卡并导出为标准 V2/V3 格式分享
- 管理多张角色卡的独立记忆与剧情分支

## 场景标签

`聊天机器人` `AI 写作` · 领域:对话与助手

## 证据(README 行号)

> L13: **Liyuan** (梨园) is an Agent-native Role-Play and Long-Form Writing platform. By reimagining coding-agent primitives
> L63: - Any OpenAI-compatible API key (e.g., DeepSeek, OpenAI, Claude via proxy, etc.)

## 星数曲线

```mermaid
xychart-beta
    title "weidu12123/Liyuan 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-31"]
    y-axis "stars" 298 --> 304
    line [299, 300, 299, 300, 302, 303, 302, 302]
```

2026-12-02 299 → 2026-12-31 302（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `c5d1f215dda1` · [字段定义](../../DATASET.md)*
