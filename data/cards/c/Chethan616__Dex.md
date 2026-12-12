# Chethan616/Dex

⭐ 11 · TypeScript · Apache-2.0 · 推送 2026-11-17 · [GitHub](https://github.com/Chethan616/Dex) · [官网](https://github.com/Chethan616/Dex/releases/latest) · 个人维护

**在 Windows PC 后台执行实际任务的 AI agent，支持手机远程派活**

面向 Windows 用户的桌面 AI agent：以自然语言下达任务，agent 在本机浏览器、账户、文件与桌面应用中执行，过程后台进行、不占用鼠标键盘，风险步骤前请求批准并提供撤销。浏览器任务使用共享 Chromium 标签页，账户操作走 50+ 服务的 API 连接器，桌面应用通过 UI Automation 驱动。引擎可选用 Claude Code、Codex 或自带 API key 的模型。任务可从 PC、Android 应用、WhatsApp 或 Telegram 发起。目前仅支持 Windows（桌面端）与 Android（手机端）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 后台驱动 Windows 应用，不占用鼠标键盘，改动带撤销按钮
- 50+ 服务连接器（Gmail、GitHub、Notion 等），经 API 而非网页点击执行
- 任务可从 PC、Android、WhatsApp、Telegram 发起，含定时例程
- 引擎可选：Claude Code、Codex，或自带 key 使用 Kimi/Qwen/MiniMax

## 适用场景

- 让它在本机浏览器比价并整理结果为可点击卡片
- 从手机远程给家中 PC 派任务并逐步审批
- 批量整理收件箱、按紧急度起草回复
- 用一句话让它在 Blender 中建模渲染 3D 场景

## 场景标签

`浏览器自动化` `GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L10: **An open-source AI agent that does real work on your Windows PC — in your browser, your files, your apps and your 
> L93: - **Your apps, in the background.** DEX works Windows apps and settings through
> L130: - **Bring your own brain.** Sign in to **Claude Code** or **Codex** with the plan

## 星数曲线

```mermaid
xychart-beta
    title "Chethan616/Dex 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-12"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-09 11 → 2026-12-12 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 low · 依据 README sha `76e3057a57d8` · [字段定义](../../DATASET.md)*
