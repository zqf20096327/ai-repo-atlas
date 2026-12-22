# 441777523/gemini-local-master-hub

⭐ 177 · JavaScript · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/441777523/gemini-local-master-hub) · [官网](https://wool.softsky.site/?sort=new) · 个人维护 · 中文 README

**让 Gemini 等云端 AI 经 MCP 直接操控本地电脑的 53 工具网关**

以 MCP 服务器形式运行在本机（npx 启动，支持 --stdio 本地模式），把文件读写改码、持久中文终端、浏览器调试与桌面操控、脚本执行、多 Agent 派单等 53 个本地工具（9 大分组）按需暴露给 Gemini 网页/桌面/手机端；同时可为 Meta Muse、Today、Manus Cue、Claude、ChatGPT、Open WebUI 等分别开独立接入链接并单独勾选工具组。附带本机回环的 Mission Control 可视控制面板（自动弹出、健康体检、OAuth 2.1 PIN 门禁、审计日志）、改动检查点自动回滚，以及 ask-gemini-mcp 反向派单桥接。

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

- 53 个本地工具按 9 大功能组组织，支持多端独立链接与工具组裁剪
- 多步连跑（单指令最多 15 步）与改动验证失败自动回滚
- 多 AI 总指挥：向 Claude Code/Codex/Antigravity/Gemini CLI 等本机 AI 派活
- 本机回环 Mission Control 面板：实时执行雷达、权限中心与审计日志

## 适用场景

- 在手机/网页版 Gemini 里远程读写本地项目代码并跑测试
- 让云端 AI 操作浏览器与桌面软件完成自动化流程
- 用 Antigravity 把重活反向派给本地 Gemini Desktop 节省额度

## 场景标签

`多智能体` `浏览器自动化` `GUI 自动化` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L52: **Gemini Local Master Hub（v2.11.4）** 原生支持 **Windows / macOS / Linux**，装在自己电脑上就能把 **53 个本地工具（9 大功能组）** 安全接进 Gemini，同
> L57: - **当「总指挥」，把电脑里所有 AI 和工具串起来**：遇到大工程，可以让 Gemini 直接派活给你自己勾选的本机 AI（Claude Code / Codex / Cline / OpenCode / Aider / DS
> L98: |**本地 IDE / 桌面端（Cursor / Claude Desktop / VS Code / Antigravity）**|标准本地模式（`--stdio`）|一行命令 `npx -y gemini-local-mast

## 星数曲线

```mermaid
xychart-beta
    title "441777523/gemini-local-master-hub 星数(近 17 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 0 --> 194
    line [3, 6, 20, 61, 72, 95, 109, 115, 125, 130, 134, 137, 146, 150, 163, 172, 177]
```

2026-12-04 3 → 2026-12-22 177（+174）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 low · 依据 README sha `b6692a18114e` · [字段定义](../../DATASET.md)*
