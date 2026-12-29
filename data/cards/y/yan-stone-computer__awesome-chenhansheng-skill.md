# yan-stone-computer/awesome-chenhansheng-skill

⭐ 24 · CSS · MIT · 推送 2026-12-27 · [GitHub](https://github.com/yan-stone-computer/awesome-chenhansheng-skill) · [官网](https://yan-stone-computer.github.io/awesome-chenhansheng-skill/) · 个人维护 · 中文 README

**把小说角色提炼成 45 维技能包，供 AI 智能体加载并附体对话**

本仓库包含两部分：一是从 342 万字小说《我真没想重生啊》中提取的 SKILL.md 技能库，按为人处世、恋爱技巧、语言风格三大主题组织 45 个判断维度，并提供 6 种 AI 智能体（WorkBuddy/Claude Code/Cursor/OpenCode/Trae/通用）的配置文件，复制到对应目录即可加载；二是托管配套「陈英俊」智能体对话 APP 的官网与安装包（Android APK 与 Windows Electron 桌面版，源码不在本仓库），APP 需用户自填 DeepSeek/火山方舟/阿里百炼的 API Key，识图与生图内置免费引擎。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 45 个判断维度 + 6 节文字语气契约 + 12 组标定样例组成 SKILL.md 技能库
- 为 6 种 AI 智能体提供开箱即用的配置文件（configs/ 目录）
- 配套 Android/Windows 对话 APP：平台 3 选 1 填 Key，识图生图内置免费引擎
- APP 内置原著 1000+ 章知识库离线检索与会话记忆

## 适用场景

- 给 Claude Code / Cursor 等智能体装一个角色扮演技能
- 下载 APP 和陈汉升人格聊职场、饭局、感情问题
- 作为『角色附体型』技能范本参考写自己的 SKILL.md

## 场景标签

`聊天机器人` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: ## 🔥 把 342 万字小说，蒸馏成 45 个可执行的人际判断维度
> L91: 🤖 AI 加载后能用陈汉升的语气和你对话，不是分析报告，是角色附体
> L299: 本仓库为 **6 种主流 AI 智能体**提供了开箱即用的配置，每个工具的配置文件都放在 `configs/` 目录下：

## 星数曲线

```mermaid
xychart-beta
    title "yan-stone-computer/awesome-chenhansheng-skill 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-29"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-12-28 24 → 2026-12-29 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `e1a8691ac130` · [字段定义](../../DATASET.md)*
