# 441777523/gemini-local-master-hub

⭐ 72 · JavaScript · AGPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/441777523/gemini-local-master-hub) · [官网](https://www.npmjs.com/package/gemini-local-master-hub) · 个人维护 · 中文 README

**把 Gemini 网页版/桌面端接入本机工具与 AI 智能体的 Windows MCP 中控**

面向 Windows 用户的 MCP 服务，共 48 个工具：文件与 Git 读写、批量检索/大纲/改码、Node.js 与 Python 原生脚本执行、PowerShell 命令、双栈浏览器控制（桥接 cua-driver 与 chrome-devtools-mcp）、桌面键鼠操控、WinRT OCR 与模板找图。支持 Antigravity 插件、Cloudflare Tunnel Streamable HTTP 与 npx --stdio 三种部署方式；dispatch_agent 可将任务异步派发给本机已装的 Claude Code/Codex/Cline 等智能体并做任务管理与验收。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 48 个 MCP 工具覆盖文件、脚本、浏览器、桌面操控与 OCR
- dispatch_agent 可插拔派活给本机自选 AI 智能体（扫描/勾选接入）
- 三种接入方式：Antigravity 插件、Cloudflare Tunnel HTTP、npx --stdio
- 零重型环境依赖，无需 Python/OpenCV/ripgrep 即可运行核心能力

## 适用场景

- 让 Gemini 网页版读写本机代码并跑脚本与校验
- 把大工程任务派给 Claude Code/Codex 等本机智能体后台执行
- 通过对话自动化操控 Windows 桌面软件与浏览器
- 手机端浏览器登录 Gemini 继续带 MCP 的会话

## 场景标签

`多智能体` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L15: **Gemini Local Master Hub（v1.6.0）** 同时支持**永久固定公网 HTTPS 隧道（Streamable HTTP + Cloudflare Named Tunnel）**与标准 **`--stdi
> L17: - **多端协同 = 中控大脑**：遇到超大型多文件工程或长耗时任务，用 `dispatch_agent` 一键异步派活给**你自己选定接入**的本机智能体（Claude Code / Codex / Cline / OpenCo

## 星数曲线

```mermaid
xychart-beta
    title "441777523/gemini-local-master-hub 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09"]
    y-axis "stars" 0 --> 78
    line [3, 6, 20, 61, 72]
```

2026-12-04 3 → 2026-12-09 72（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `f30094f3a121` · [字段定义](../../DATASET.md)*
