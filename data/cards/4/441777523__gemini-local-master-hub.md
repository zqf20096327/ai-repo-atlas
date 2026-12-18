# 441777523/gemini-local-master-hub

⭐ 146 · JavaScript · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/441777523/gemini-local-master-hub) · [官网](https://wool.softsky.site/?sort=new) · 个人维护 · 中文 README

**把 Gemini 等云端 AI 接入本地电脑的 MCP 中枢，提供 53 个本地工具**

一个本地 MCP 服务器（npm 包，Node 运行），把 Gemini 网页/桌面/手机端及其他云端 AI（Meta Muse、Today、Manus Cue、Claude、ChatGPT、Open WebUI 等）通过远程 MCP 或 OpenAPI 3.1 接口连到本机，提供 53 个工具、9 大分组：文件批量读写与校验失败自动回滚、持久中文终端（PowerShell/Bash/Python/Node）、浏览器调试与 CUA 操控、桌面控制与离线 OCR、向本机 Claude Code/Codex/Gemini CLI 等派活。带 127.0.0.1 回环的可视控制台、OAuth 2.1 PIN 门禁、目录白名单与审计日志。支持 Windows/macOS/Linux。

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

- 53 个本地工具分 9 组，支持按客户端独立勾选与权限隔离
- 多步流水线（最多 15 步）与改码验证失败自动回滚
- 多端标签页隔离、桌面操作排队防冲突、共享本地记忆
- 本机 Mission Control 控制台：实时执行视图、P95 耗时看板、一键熔断

## 适用场景

- 让网页版/手机端 Gemini 直接读写本机代码并跑测试
- 多个云端 AI 同时操控同一台电脑而不互相抢工具
- 给本机的 Claude Code/Codex 等 CLI 派发后台任务
- 浏览器自动化中遇到扫码登录时转人工接力

## 场景标签

`浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: *支持 Windows / macOS / Linux · 内置 53 个本地工具（9 大功能组按需开关）· 开箱即用可视控制台 · 免费永久公网直连*
> L52: **Gemini Local Master Hub（v2.10.1）** 原生支持 **Windows / macOS / Linux**，装在自己电脑上就能把 **53 个本地工具（9 大功能组）** 安全接进 Gemini，同
> L57: - **当「总指挥」，把电脑里所有 AI 和工具串起来**：遇到大工程，可以让 Gemini 直接派活给你自己勾选的本机 AI（Claude Code / Codex / Cline / OpenCode / Aider / DS

## 星数曲线

```mermaid
xychart-beta
    title "441777523/gemini-local-master-hub 星数(近 13 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 0 --> 160
    line [3, 6, 20, 61, 72, 95, 109, 115, 125, 130, 134, 137, 146]
```

2026-12-04 3 → 2026-12-18 146（+143）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d906c2e67d76` · [字段定义](../../DATASET.md)*
