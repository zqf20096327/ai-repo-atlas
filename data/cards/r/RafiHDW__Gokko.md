# RafiHDW/Gokko

⭐ 8 · Dart · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/RafiHDW/Gokko) · [官网](https://rafihdw.github.io/Gokko/) · 个人维护

**面向角色扮演用户的本地 AI 聊天应用（Android/Windows）**

基于 Flutter 的本地 AI 角色扮演聊天应用，Glaze 的精简分支。支持接入任意 OpenAI 兼容 Chat Completion API（需用户自备 key），本地 SQLite 存储角色、聊天、预设、世界书与正则规则；兼容 SillyTavern V2 角色卡（PNG/JSON）与 .zip 备份导入导出；自带长对话摘要压缩以降低 token 消耗、MemoryBook 自动记忆、插件安装（.glzp/.tpg）与可选的文生图（SwarmUI/ComfyUI/A1111 或在线服务）。聚焦 Android 与 Windows 平台，AGPL v3 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 兼容 SillyTavern V2 角色卡（PNG/JSON）与 .zip/.tbk 备份导入
- 长对话自动摘要替换旧消息，降低每次回复的 token 消耗
- 本地 SQLite 存储全部数据，支持单文件备份跨设备迁移
- 可选接 SwarmUI/ComfyUI/A1111 在场景变化时重绘背景与回复内插图

## 适用场景

- 在 Android/Windows 上用自己的 API key 进行 AI 角色扮演
- 把 SillyTavern 角色卡和聊天记录导入到另一个前端使用
- 长对话下控制 token 开销并保留剧情记忆
- 按场景自动切换聊天背景图与内嵌插图

## 场景标签

`聊天机器人` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L8: Gokko (ごっこ, as in ごっこ遊び, "playing pretend") is a local AI roleplay chat app built with Flutter, based on Glaze by hy
> L18: - **OpenAI-compatible APIs**: Connect to any Chat Completion provider, with built-in parsing for native reasoning b
> L21: - **Long chats that cost less**: The AI rereads the chat for every reply, so a growing chat costs more and more tok

## 星数曲线

```mermaid
xychart-beta
    title "RafiHDW/Gokko 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 8
    line [5, 6, 7, 7]
```

2026-12-30 5 → 2027-01-02 7（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `8218919d8aea` · [字段定义](../../DATASET.md)*
