# Rannichan/Tavern-Harness

⭐ 56 · TypeScript · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/Rannichan/Tavern-Harness) · [官网](https://rannichan.github.io/Tavern-Harness/) · 个人维护

**本地运行的 AI 角色扮演与跑团游戏环境，接入自有模型即玩**

Tavern Harness 是一个以角色扮演和桌面 RPG 游戏为核心的应用，通过 npm 一键启动或安装包/Android 安装包运行，数据存储在本地主机。首次启动后在设置中配置任意 OpenAI 兼容 chat/completions 接口（Base URL + API Key）即可对话。角色被构建为带可扩展工具的 agent，内置骰子与可编辑的 Memory 长期记忆工具，支持每房间六角色的群聊回合管理；内建的 Tavern Keeper 助手可代为创建角色卡、跑团场景与自定义工具。兼容 Tavern 生态，支持 PNG 角色卡一键导入、整局游戏导出分享，并支持 Skills 发现与导入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任意 OpenAI 兼容 chat/completions API 均可接入，含本地模型
- 角色为带工具的 agent，内置骰子与 Memory 长期记忆工具
- 单房间最多六角色的群聊与回合顺序管理
- 兼容 Tavern 生态，支持 PNG 角色卡导入与整局游戏分享

## 适用场景

- 用自选模型跑 AI 角色扮演和跑团（D&D）游戏
- 创建带工具和长期记忆的角色卡并分享给朋友
- 让 Tavern Keeper 助手代为设计场景与工具

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L80: 1. **Add a provider**: enter a name, Base URL, and API Key. Any OpenAI-compatible `chat/completions` API is support
> L111: The tavern is designed around AI assistance to make creating and playing games easier.

## 星数曲线

```mermaid
xychart-beta
    title "Rannichan/Tavern-Harness 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 46 --> 52
    line [47, 48, 51, 51]
```

2026-12-28 47 → 2027-01-02 51（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `fc411978dc35` · [字段定义](../../DATASET.md)*
