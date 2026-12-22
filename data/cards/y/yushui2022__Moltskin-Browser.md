# yushui2022/Moltskin-Browser

⭐ 260 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/yushui2022/Moltskin-Browser) · [官网](https://github.com/yushui2022/Moltskin-Browser/releases) · 个人维护 · 中文 README

**给多账号与 AI Agent 用的开源反检测指纹浏览器**

基于对 Chromium 159 打了 10 个 C++ 补丁的反检测指纹浏览器，每个 profile 提供独立硬件/Canvas/WebGL/WebRTC 指纹、独立 cookies 与代理，支持 Excel/CSV/JSON/AdsPower/BitBrowser 批量导入（2,000 行/批、external_id 幂等重试）。既可作为可视化桌面多账号浏览器，也可通过内置 63 工具 MCP、moltskin-browser CLI 或 3 行 CDP 代码作为 Playwright/browser-use 等 Agent 的隔离 Chromium 后端。发布前有人工审批门，不含验证码绕过。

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

- 10 个 C++ 补丁的 Chromium 159 内核，桌面版内核开箱即用
- 11,474 条双平台一致性硬件指纹池（无放回抽样）
- 内置 63 工具零 Runtime.enable 的 MCP 与 CLI 控制
- 发布/提交动作默认人工审批，无云遥测

## 适用场景

- 多区域店铺/品牌账号的隔离管理
- 给 Claude Code/Codex/Cursor 配置带独立指纹的浏览器后端
- 本地化 QA 与隐私隔离浏览
- 从 AdsPower/BitBrowser 批量迁移账号资料

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L25: **Moltskin** is an open-source **anti-detect fingerprint browser** built on 10 orthogonal C++ patches for Chromium 
> L58: > **Project Stage, Intended Use & Built-In Safeguards (`Beta`)**: Moltskin is designed for **authorized multi-regio
> L75: - **Claude Code / Codex / Cursor via MCP** *(isolated cookies, per-profile proxy & zero-`Runtime.enable` page contr

## 星数曲线

```mermaid
xychart-beta
    title "yushui2022/Moltskin-Browser 星数(近 16 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 0 --> 284
    line [20, 21, 22, 23, 24, 37, 50, 62, 64, 77, 79, 86, 100, 226, 244, 260]
```

2026-12-04 20 → 2026-12-22 260（+240）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `081ec6118a96` · [字段定义](../../DATASET.md)*
