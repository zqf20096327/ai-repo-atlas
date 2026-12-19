# 441777523/gemini-local-master-hub

⭐ 163 · JavaScript · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/441777523/gemini-local-master-hub) · [官网](https://wool.softsky.site/?sort=new) · 个人维护 · 中文 README

**让 Gemini 等云端 AI 通过 MCP 安全操控本地电脑的工具服务**

本机运行的 MCP 服务，把 53 个本地工具（9 大分组）接入 Gemini 及其他支持远程 MCP 的云端 AI，覆盖文件读写与批量改码、持久中文终端、浏览器 DevTools 与桌面自动化、OCR/截图定位、多 Agent 派单（Claude Code / Codex / Gemini CLI 等）与反向派单桥接。带本机 Mission Control 控制面板，提供 OAuth 2.1 + PIN 门禁、目录白名单、改动检查点回滚与审计日志。支持 Windows/macOS/Linux，含公网隧道接入与仅本机回环的控制台。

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

- 53 个本地工具按 9 大分组管理，控制台可一键开关
- 改码自动跑检查，失败自动回滚并保留检查点
- 多云端 AI 各自独立链接接入，工具组按链接单独勾选
- 内建 OAuth 2.1 + 一次性 PIN、目录白名单与脱敏审计日志

## 适用场景

- 让网页版/手机端 Gemini 直接读写本机项目、跑终端命令
- 在对话中操控浏览器与桌面软件，遇到验证码弹提醒人工接手
- 把重活派给本机 Claude Code / Codex / Gemini CLI 后台执行
- 多款云端 AI 共用一台电脑并做权限与工具隔离

## 场景标签

`浏览器自动化` `GUI 自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L52: **Gemini Local Master Hub（v2.11.0）** 原生支持 **Windows / macOS / Linux**，装在自己电脑上就能把 **53 个本地工具（9 大功能组）** 安全接进 Gemini，同
> L57: - **当「总指挥」，把电脑里所有 AI 和工具串起来**：遇到大工程，可以让 Gemini 直接派活给你自己勾选的本机 AI（Claude Code / Codex / Cline / OpenCode / Aider / DS
> L98: |**本地 IDE / 桌面端（Cursor / Claude Desktop / VS Code / Antigravity）**|标准本地模式（`--stdio`）|一行命令 `npx -y gemini-local-mast

## 星数曲线

```mermaid
xychart-beta
    title "441777523/gemini-local-master-hub 星数(近 14 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 0 --> 164
    line [3, 6, 20, 61, 72, 95, 109, 115, 125, 130, 134, 137, 146, 150]
```

2026-12-04 3 → 2026-12-19 150（+147）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `b50221a1b9e3` · [字段定义](../../DATASET.md)*
