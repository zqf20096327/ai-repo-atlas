# minorun365/unslop-ai-app

⭐ 50 · JavaScript · Apache-2.0 · 推送 2026-11-25 · [GitHub](https://github.com/minorun365/unslop-ai-app) · 个人维护

**给 AI agent 用的界面去AI感规则与检查脚本集**

面向日语 Web 界面的规则集与检查脚本，供 Claude Code 等 AI agent 读取使用，人也可直接阅读。包含三个技能：通用应用界面设计（信息减法、配色、日文排版、间距）、agent 聊天界面专项（思考中/工具运行状态、登录页、人前演示画面）、iOS Simulator 移动端检查流程，另附无依赖的 Node 检查脚本与 before/after 示例页面。通过将仓库放入 ~/.claude/skill-repos 并复制技能目录安装，需 Node.js 18+；iOS 检查需 Xcode。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个技能覆盖通用 UI、agent 聊天界面与移动端检查
- 无依赖 Node.js 检查脚本检测 AI 风格写法，检出 0 项时以退出码 0 结束
- 带 before/after 示例页面验证检查脚本反应
- 日文排版、界面文案与 iPhone 验证方式均纳入规则范围

## 适用场景

- 让 Claude Code 生成或修整不像 AI 拼凑的界面
- 制作面向日语用户的聊天/agent 应用界面
- 向他人展示前对界面做一轮检查
- 排查页面在 iOS Safari/主屏 Web 应用/内嵌浏览器中的问题

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: **AI臭くないAIエージェントアプリを作るスキル**
> L5: Webアプリの画面を「AIが作った感じ」にしないための規則と検査スクリプトです。Claude Code などのAIエージェントに読ませるスキルの形にしてあり、人が読んでもそのまま使えます。
> L44: 1. リポジトリを `~/.claude/skill-repos/unslop-ai-app` へ置く。無ければ `git clone`、あれば `git pull` を実行する

## 星数曲线

```mermaid
xychart-beta
    title "minorun365/unslop-ai-app 星数(近 9 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-20", "2026-11-23", "2026-11-26", "2026-12-04"]
    y-axis "stars" 38 --> 51
    line [39, 41, 43, 42, 43, 45, 48, 50, 50]
```

2026-11-10 39 → 2026-12-04 50（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `404acb0a4ca8` · [字段定义](../../DATASET.md)*
