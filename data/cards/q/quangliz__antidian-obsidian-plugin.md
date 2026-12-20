# quangliz/antidian-obsidian-plugin

⭐ 7 · TypeScript · 0BSD · 推送 2026-12-19 · [GitHub](https://github.com/quangliz/antidian-obsidian-plugin) · [官网](https://quangliz.github.io/antidian-obsidian-plugin/) · 个人维护 · 中文 README

**让 Antigravity agent 读写编辑 Obsidian 笔记的插件**

Obsidian 社区插件，将 Google 的 Antigravity agent 接入笔记库：支持侧栏聊天、@ 引用笔记、附加图片/音频/文件、按会话选择模型与思考级别。所有编辑以 diff 形式内联呈现，需 Accept/Reject 确认，且带冲突感知的撤销/重做与快照记录。提供 Ask/Plan/Auto 三种权限模式、AGENTS.md 库级规则、.agents/skills/ 自定义技能、MCP 工具服务器接入与多会话标签。需 Obsidian Desktop 1.7.2+ 与 Google 账号登录，不支持移动端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | 0BSD |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 编辑以 diff 内联呈现，Accept/Reject 确认后方可落盘，支持撤销/重做
- Ask/Plan/Auto 三种权限模式控制 agent 的读写边界
- AGENTS.md/GEMINI.md 库级与文件夹级规则，及 .agents/skills/ 自定义技能
- 多会话标签、侧问/分叉线程与对话保存为笔记

## 适用场景

- 在 Obsidian 中对话式查询和整理已有笔记
- 让 agent 提议笔记修改并逐条审核后应用
- 用自定义技能固化每周回顾等重复工作流

## 场景标签

`知识库管理` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6:  Chat with your notes and let Google's Antigravity agent read, write, and edit them with you.
> L22: Antidian brings Google's Antigravity agent into Obsidian and gives it careful, reviewable access to your vault. It 

## 星数曲线

```mermaid
xychart-beta
    title "quangliz/antidian-obsidian-plugin 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-18", "2026-12-20"]
    y-axis "stars" 5 --> 8
    line [6, 7, 7]
```

2026-12-12 6 → 2026-12-20 7（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `0a5e57addd2d` · [字段定义](../../DATASET.md)*
