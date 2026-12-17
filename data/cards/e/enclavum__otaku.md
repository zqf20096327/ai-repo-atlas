# enclavum/otaku

⭐ 182 · Python · AGPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/enclavum/otaku) · [官网](https://otaku.sh) · 组织维护

**本地运行的 LLM 角色扮演前端：连接本地后端与云厂商进行互动叙事**

Otaku 是一个开源 LLM 前端，运行在用户本机，连接本地 LLM 后端与云服务提供商，提供 Web（针对移动端优化）和终端两种界面。核心机制包括：短期/长期记忆系统（场景划分与两级摘要）、上下文管理（中间消息替换为摘要、token 分区统计）、后台 agent（Supervisor 维护故事状态、Extractor 提取摘要与角色、Warm-up 预填充 KV cache）、场景插画生成与书籍视图重读。数据存于本地 SQLite，支持静态加密与每日备份；支持 HTTPS 与密码保护。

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

- Web 与终端双界面，故事与功能共享
- 两级摘要的记忆系统与上下文 token 分区展示
- 四个后台 agent：Supervisor/Extractor/Illustrator/Warm-up
- 本地 SQLite 存储、每日备份与可选静态加密

## 适用场景

- 在本地 LLM 上进行角色扮演与互动小说创作
- 移动端浏览器连接自托管 Web 界面游玩
- 在终端里像使用编码 agent 一样进行对话叙事
- 长篇故事中自动生成场景摘要与角色档案

## 场景标签

`聊天机器人` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L10: Otaku is a free open source LLM frontend for roleplay. It runs on your machine and connects to
> L124: **Memory system** — otaku has *short-term* and *long-term* memories. Short-term memory is updated
> L161: ### Agentic support

## 星数曲线

```mermaid
xychart-beta
    title "enclavum/otaku 星数(近 15 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 160 --> 180
    line [161, 163, 164, 165, 167, 169, 170, 171, 172, 174, 175, 176, 178, 179, 179]
```

2026-11-18 161 → 2026-12-17 179（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `cd5e6ee926bf` · [字段定义](../../DATASET.md)*
