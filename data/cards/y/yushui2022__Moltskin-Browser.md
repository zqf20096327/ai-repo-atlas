# yushui2022/Moltskin-Browser

⭐ 86 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/yushui2022/Moltskin-Browser) · [官网](https://github.com/yushui2022/Moltskin-Browser/releases) · 个人维护 · 中文 README

**面向多账号与 AI Agent 的开源反检测指纹浏览器**

基于 10 个正交 C++ 补丁的 Chromium 159 构建：每个 profile 提供独立的硬件/Canvas/WebGL/WebRTC 指纹、独立 Cookie 与独立代理，字体与硬件池按市场份额加权采样。既可作为桌面多账号浏览器（macOS/Windows/Linux 安装包），也可通过 PyPI 包作为隔离的隐身 Chromium 后端，经 MCP（63 个工具）、CLI 或 3 行 CDP 接入 Claude Code、Codex、Cursor、Playwright、browser-use。发布动作默认人工审批，无内置验证码绕过，无云端遥测，未做独立第三方安全审计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 10 个 C++ 补丁的 Chromium 159 内核（BrowserScan/CreepJS/rebrowser-bot-detector 探测指标在 README 中给出）
- 11,474 条 macOS/Windows 硬件指纹池，不放回采样
- 63 工具零 Runtime.enable 的 MCP 及 moltskin-browser CLI，支持 Playwright/browser-use/Stagehand 经 CDP 接入
- 支持从 Excel/CSV/JSON/AdsPower/BitBrowser 批量导入，external_id 幂等重试

## 适用场景

- 多区域品牌/店铺账号的隔离管理
- 给 Claude Code/Codex/Cursor 等编码 Agent 提供带独立指纹与代理的浏览器后端
- 本地化 QA 与隐私隔离浏览
- 批量迁移既有指纹浏览器中的 profile

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L26: **Moltskin** is an open-source **anti-detect fingerprint browser** built on 10 orthogonal C++ patches for Chromium 
> L52: > **Project Stage, Intended Use & Built-In Safeguards (`Beta`)**: Moltskin is designed for **authorized multi-regio

## 星数曲线

```mermaid
xychart-beta
    title "yushui2022/Moltskin-Browser 星数(近 12 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 14 --> 92
    line [20, 21, 22, 23, 24, 37, 50, 62, 64, 77, 79, 86]
```

2026-12-04 20 → 2026-12-18 86（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `b597082285fe` · [字段定义](../../DATASET.md)*
