# SillyBunnyTeam/SillyBunny

⭐ 170 · JavaScript · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/SillyBunnyTeam/SillyBunny) · 组织维护

**SillyTavern 的分支前端：自托管角色扮演聊天界面**

SillyTavern 的 fork，前端经重设计为 GNOME/KDE 风格的图形 shell，覆盖桌面与移动端；运行时基于 Bun（可切换 Node.js），通过启动器脚本自动安装依赖、检查更新并启动服务器实例。功能包括内置教程与推荐扩展的主页、轻量级聊天内 agentic 系统（pre/sidecar/post agent）、额外聊天模式、全局搜索、主题与扩展支持。项目自称 beta 质量，重度使用 LLM 辅助开发，主打角色扮演与创意写作场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 基于 Bun 的运行时并提供 Node.js 回退，启动器自动装依赖与更新
- 聊天内轻量 agentic 系统：pre/sidecar/post agent 配合主生成
- 图形 shell UI 覆盖桌面与移动端，含顶栏/底栏/分层导航
- 预置教程、扩展仓库、对话预设与助手卡片（Bunny Guide 等）

## 适用场景

- 自托管一个角色扮演/创意写作聊天前端
- 在桌面和手机上管理与角色的对话和角色卡
- 在聊天中使用轻量 agent 完成辅助小任务

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L9: SillyBunny is an elegant fork of SillyTavern, designed with a clean, graphical shell UI for both desktop and mobile,
> L153: 2. **A focus on roleplay and storytelling.** SillyBunny has a more opinionated purpose than upstream SillyTavern. 
> L154: 3. **Modernised features.** We aim to constantly implement new and interesting features that can take advantage of

## 星数曲线

```mermaid
xychart-beta
    title "SillyBunnyTeam/SillyBunny 星数(近 7 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-23", "2026-12-26"]
    y-axis "stars" 163 --> 171
    line [166, 167, 166, 164, 168, 170, 170]
```

2026-12-07 166 → 2026-12-26 170（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `8f0b37e9c269` · [字段定义](../../DATASET.md)*
