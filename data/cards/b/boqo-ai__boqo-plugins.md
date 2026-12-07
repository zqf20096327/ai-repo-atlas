# boqo-ai/boqo-plugins

⭐ 3 · MIT · 推送 2026-11-15 · [GitHub](https://github.com/boqo-ai/boqo-plugins) · [官网](https://boqo.ai/mcp) · 组织维护

**面向 Claude Code 的社媒运营 agent 插件与远程 MCP 服务器入口**

boqo 官方为 Claude Code 提供的插件与插件市场，将 Claude Code 连接到 boqo 的远程 MCP 服务器（streamable HTTP，OAuth 登录），并附带使用技能。功能覆盖查找候选视频、把长视频切成带动画字幕的竖屏短剪、剪辑 Twitch/Kick 直播片段、排期或自动发布到 TikTok/Instagram/YouTube，以及分析数据、音频增强、人脸模糊、生成多份不重复副本等 60 余个工具调用。按 boqo 计划计费消耗 credits，可设每日额度上限与随时撤销连接；也支持 Claude、ChatGPT、Cursor、VS Code 等其他 MCP 客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 插件 + 远程 MCP 服务器接入方式，另支持直接以 MCP 添加
- 60+ 工具覆盖找素材、生成短剪、直播实时剪辑、排期与自动发布
- 支持 Twitch/Kick 直播进行中的时刻捕捉剪辑
- credits 消耗模型，可按连接设每日上限与撤销授权

## 适用场景

- 把长播客视频自动切成多条竖屏短剪并按日排期发布
- 直播时自动捕捉精彩瞬间生成片段
- 在同一处查看账号积分与近期帖子表现数据

## 场景标签

`图像视频处理` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **boqo is an autonomous AI agent for social media**, for creators, brands and products. It finds videos worth postin
> L5: This repository is the official boqo plugin and marketplace for Claude Code. It connects Claude Code to boqo's remot

## 星数曲线

```mermaid
xychart-beta
    title "boqo-ai/boqo-plugins 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-07"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-04 3 → 2026-12-07 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `304eb3cb6f32` · [字段定义](../../DATASET.md)*
