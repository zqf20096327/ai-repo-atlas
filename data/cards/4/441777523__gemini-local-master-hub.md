# 441777523/gemini-local-master-hub

⭐ 146 · JavaScript · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/441777523/gemini-local-master-hub) · [官网](https://wool.softsky.site/?sort=new) · 个人维护 · 中文 README

**MCP 服务器：让 Gemini 等云端 AI 直接操作本地电脑**

本地运行的 MCP 服务器，将 53 个本地工具（9 大功能组）通过远程 MCP 接口接入 Gemini 网页/桌面/手机端，并支持给 Meta Muse、Today、Manus Cue、Claude、ChatGPT 等云端 AI 开独立链接，每条链接可单独勾选工具分组。工具覆盖文件读写与代码修改（验证失败自动回滚）、持久中文终端、浏览器 DevTools 与桌面操控、多 Agent 派单。自带本机控制台（127.0.0.1 回环）、OAuth 2.1 PIN 门禁、目录白名单与审计日志。支持 Windows/macOS/Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 53 个本地工具按 9 大功能组开关，可按客户端细粒度授权
- 代码修改带自动检查与回滚（检查点一键还原）
- 浏览器与桌面操控：DevTools 调试、CUA 操作、离线 OCR
- 可派活给本机 Claude Code/Codex/Gemini CLI 等工具

## 适用场景

- 在手机或网页版 Gemini 里远程查文件、改代码、跑脚本
- 让云端 AI 操作浏览器完成填表、调试等本机任务
- 多款云端 AI 共用一台电脑并隔离各自工具权限

## 场景标签

`多智能体` `浏览器自动化` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L52: **Gemini Local Master Hub（v2.11.0）** 原生支持 **Windows / macOS / Linux**，装在自己电脑上就能把 **53 个本地工具（9 大功能组）** 安全接进 Gemini，同
> L91: |**Gemini（网页版 / 桌面端 / 手机端）**|远程 MCP（主力推荐）|默认链接粘贴进 Gemini「关联应用」就能直连；电脑开对话后手机 App 也能继续用，手机浏览器网页版可直接新开对话 ✅|
> L98: |**本地 IDE / 桌面端（Cursor / Claude Desktop / VS Code / Antigravity）**|标准本地模式（`--stdio`）|一行命令 `npx -y gemini-local-mast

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `e17ff08c9cc7` · [字段定义](../../DATASET.md)*
