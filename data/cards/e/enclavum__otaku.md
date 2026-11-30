# enclavum/otaku

⭐ 169 · Python · AGPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/enclavum/otaku) · [官网](https://otaku.sh) · 组织维护

**本地运行的角色扮演与创意写作 LLM 前端**

开源 LLM 前端，面向角色扮演场景，在本机运行并连接本地后端与云端提供商。提供网页（针对移动端优化）与终端两套界面；内置短期/长期记忆系统（场景拆分与两级摘要）、上下文管理与 token 分段统计、角色卡导入（含 SillyTavern）、故事模式、后台 Agent（supervisor/extractor/warm-up）。单命令安装且自动发现本地后端与模型；数据存于本地 SQLite，支持静态加密与每日备份。要求 Python 3.11+。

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

- 网页与终端双界面，故事与功能共享
- 短期/长期记忆与两级摘要，角色视角摘要
- 上下文分段 token 统计与自定义上下文上限
- 后台 Agent：状态跟踪、摘要抽取、本地后端预热

## 适用场景

- 连接本地 LLM 后端玩角色扮演故事
- 长篇互动小说写作，让 LLM 续写剧情
- 从 SillyTavern 导入角色卡开展对话

## 场景标签

`聊天机器人` `AI 写作` · 领域:对话与助手

## 证据(README 行号)

> L1: # otaku — AI roleplay app
> L10: Otaku is a free open source LLM frontend for roleplay. It runs on your machine and connects to
> L11: your local LLM backends and cloud providers. Otaku offers two interfaces — web (optimized for

## 星数曲线

```mermaid
xychart-beta
    title "enclavum/otaku 星数(近 20 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-28", "2026-11-30"]
    y-axis "stars" 141 --> 171
    line [144, 145, 147, 149, 150, 143, 155, 158, 159, 158, 159, 160, 162, 161, 163, 164, 165, 167, 169, 169]
```

2026-10-28 144 → 2026-11-30 169（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `c3a6d5092648` · [字段定义](../../DATASET.md)*
