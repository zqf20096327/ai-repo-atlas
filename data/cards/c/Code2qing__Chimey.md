# Code2qing/Chimey

⭐ 20 · Python · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/Code2qing/Chimey) · 个人维护 · 中文 README

**面向 Telegram 群组的 AI 群友机器人：记忆、人设、语音与主动插话**

基于 aiogram 的 Telegram 群聊 AI 机器人，为群组提供长期可搜索的群史记忆、可切换人设与绑定音色、图像理解、语音回复与主动参与机制。记忆侧采用规则分块加 pgvector/pg_textsearch/pg_bigm 混合检索，并处理相对时间查询、事件计数、回复链、事实溯源等群聊难点；管理员通过 Telegram 内联 DM 控制台在线配置模型供应商、TTS、限流与多机器人归属，支持中英双语界面，无需重启。部署提供交互式 deploy.sh、Docker Compose 或本地 uv 源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 群史长期记忆检索：pgvector 向量 + BM25 + CJK 子串加速，消息深链溯源
- 人设与音色绑定，群内 /persona 一键切换
- 双轨主动参与机制，按时机插话
- Super Admin Telegram DM 控制台在线配置供应商、TTS 与限流

## 适用场景

- 给自己的 Telegram 群加一个记得住群史、能看图回语音的 AI 群友
- 导入 Telegram Desktop 导出的历史消息建立可搜索群档案
- 在同一控制台管理多个机器人与多群人设

## 场景标签

`聊天机器人` `Agent 记忆` `RAG` `语音合成` · 领域:Agent 开发

## 证据(README 行号)

> L17: **Chimey** is an AI groupmate built specifically for Telegram groups and supergroups, engineered to solve the class
> L154:  - **🌐 Models & Providers**: Tap **➕ Add Provider** (presets for OpenAI, Anthropic, Google Gemini, DeepSeek, OpenR

## 星数曲线

```mermaid
xychart-beta
    title "Code2qing/Chimey 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-24", "2026-12-25", "2026-12-28"]
    y-axis "stars" 17 --> 21
    line [18, 19, 20, 20]
```

2026-12-19 18 → 2026-12-28 20（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `8a560177d6a4` · [字段定义](../../DATASET.md)*
