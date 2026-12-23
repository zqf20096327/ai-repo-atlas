# 441777523/gemini-local-master-hub

⭐ 187 · JavaScript · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/441777523/gemini-local-master-hub) · [官网](https://wool.softsky.site/?sort=new) · 个人维护 · 中文 README

**让 Gemini 等云端 AI 通过 MCP 操控本地电脑的 53 工具服务器**

一个本地运行的 MCP 服务器，将 53 个本地工具（9 大功能组）接入 Gemini 网页/桌面/手机端，并兼容 Meta Muse、Today、Manus Cue、Claude、ChatGPT、Open WebUI 等云端 AI。功能组覆盖文件/代码操作、持久中文终端、浏览器调试与自动化、Win32 桌面操控、多本机 AI 派单（Claude Code/Codex/Antigravity 等）与共享备忘录。提供 Mission Control 本机控制面板、目录白名单、OAuth 2.1 PIN 门禁、改动检查点回滚与公网隧道接入。支持远程 MCP 与 --stdio 本地模式。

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

- 53 个本地工具分 9 组按需开关，支持多云端 AI 各自独立接入链接
- 反向派单：Antigravity 可将重活甩给本地 Gemini Desktop（ask-gemini-mcp）
- 浏览器双栈控制 + 桌面操控（~9ms Win32 引擎、离线 OCR、找图标）
- 代码修改自动跑检查、失败回滚，带检查点一键还原

## 适用场景

- 在手机或网页版 Gemini 里直接读写本地项目、跑终端命令
- 让云端 AI 操作浏览器调试网页、操控桌面软件
- 把大工程派给本机 Claude Code/Codex 等 AI 后台执行
- 多款云端 AI 共用一台电脑并隔离各自权限与工具

## 场景标签

`浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L52: **Gemini Local Master Hub（v2.11.5）** 原生支持 **Windows / macOS / Linux**，装在自己电脑上就能把 **53 个本地工具（9 大功能组）** 安全接进 Gemini，同
> L57: - **当「总指挥」，把电脑里所有 AI 和工具串起来**：遇到大工程，可以让 Gemini 直接派活给你自己勾选的本机 AI（Claude Code / Codex / Cline / OpenCode / Aider / DS
> L98: |**本地 IDE / 桌面端（Cursor / Claude Desktop / VS Code / Antigravity）**|标准本地模式（`--stdio`）|一行命令 `npx -y gemini-local-mast

## 星数曲线

```mermaid
xychart-beta
    title "441777523/gemini-local-master-hub 星数(近 18 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 0 --> 205
    line [3, 6, 20, 61, 72, 95, 109, 115, 125, 130, 134, 137, 146, 150, 163, 172, 177, 187]
```

2026-12-04 3 → 2026-12-23 187（+184）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `36ee09e88ba5` · [字段定义](../../DATASET.md)*
