# minorun365/unslop-ai-app

⭐ 54 · JavaScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/minorun365/unslop-ai-app) · 个人维护

**让 AI 代理生成的应用界面不带“AI感”的技能集**

面向 Claude Code、Codex 等支持技能的 AI 代理，提供日语界面向的 UI 设计技能集：包含减少多余元素的 app-ui-design、聊天/代理界面专属规范的 agent-app-ui、用 iOS Simulator 检查移动端的 mobile-web-check，以及检测“AI 风格”写法的检查脚本 check-ui.mjs。内容涵盖思考中/工具执行状态显示、登录页、日文排版、色彩对比等，并附 before/after 示例画面。安装需 Node.js 22.20+（检查脚本 Node 18+ 即可），iOS 确认需 Xcode。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个技能模块：app-ui-design、agent-app-ui、mobile-web-check
- 检测 AI 风格写法的检查脚本 check-ui.mjs，0 条指点时退出码为 0
- 提供故意做坏的 before 画面与改正后的 after 画面示例
- 支持自然语言委托：让代理自动执行检查脚本与 iPhone 显示确认

## 适用场景

- 让 AI 代理生成或修正 Web 应用界面时避免模板化的 AI 风格
- 制作日语界面时检查排版与文案
- 展示前对画面做一轮检查
- 在 iPhone/iOS Safari 上确认移动端显示

## 场景标签

 · 领域:开发工具/UI 设计

## 证据(README 行号)

> L3: AIエージェントのアプリやWebアプリの画面を「AIが作った感じ」にしないためのスキルです。Claude Code や Codex など、スキルに対応したAIエージェントで使えます。
> L15: |`skills/app-ui-design`|情報の引き算、AIらしく見える定番の型と直し方、画面の文言、色とコントラスト、日本語の組版、余白、動き、出す前の確認。画面のソースからAIらしく見える書き方を検出する検査スクリプト 

## 星数曲线

```mermaid
xychart-beta
    title "minorun365/unslop-ai-app 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-18", "2026-12-19", "2027-01-01", "2027-01-02"]
    y-axis "stars" 49 --> 55
    line [50, 51, 52, 53, 54, 54]
```

2026-12-03 50 → 2027-01-02 54（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `abf04b83b9b5` · [字段定义](../../DATASET.md)*
