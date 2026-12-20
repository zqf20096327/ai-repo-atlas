# minorun365/unslop-ai-app

⭐ 53 · JavaScript · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/minorun365/unslop-ai-app) · 个人维护

**给 AI Agent 应用开发者：消除**

以 Claude Code 等 AI 代理读取的技能形式提供的规则集和检查脚本，用于避免生成 AI Agent 应用程序和 Web 应用程序界面时产生“AI 生成感”。包含三个技能：通用界面设计的 app-ui-design、针对聊天/代理界面的 agent-app-ui 以及移动端验证的 mobile-web-check，此外还包含一个无依赖关系的检查脚本 tools/check-ui.mjs，当检测到像 AI 生成的描述时会返回非零退出码。需要 Node.js 18 或更高版本；iOS 验证需要 Xcode。也可以作为人类阅读的程序手册使用。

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

- 提供三个方向的技能：app-ui-design / agent-app-ui / mobile-web-check
- 无依赖关系的 UI 检查脚本 tools/check-ui.mjs（check-ui-ignore 可用于排除）
- 使用 iOS Simulator 进行的移动端显示验证流程
- 包含 Chat 界面特有的规范：登录界面和状态显示等

## 适用场景

- 在将界面创建委托给 Claude Code 时，避免生成 AI 特有的设计
- 在向他人展示前，使用检查脚本检查屏幕
- 确认 Web 应用是否在 iPhone Safari / 主屏幕 Web 应用中正常运行

## 场景标签

 · 领域:开发工具/前端 UI 质量

## 证据(README 行号)

> L3: AIエージェントのアプリやWebアプリの画面を「AIが作った感じ」にしないための規則と検査スクリプトです。Claude Code などのAIエージェントに読ませるスキルとして書いていますが、人が手順書として読んでも使えます。
> L15: |`skills/app-ui-design`|情報の引き算、AIらしく見える定番の型と直し方、画面の文言、色とコントラスト、日本語の組版、余白、動き、出す前の確認|

## 星数曲线

```mermaid
xychart-beta
    title "minorun365/unslop-ai-app 星数(近 7 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-26", "2026-12-10", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 44 --> 54
    line [45, 48, 50, 51, 52, 53, 53]
```

2026-11-21 45 → 2026-12-20 53（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `6c64c7e8628a` · [字段定义](../../DATASET.md)*
