# 441777523/gemini-local-master-hub

⭐ 172 · JavaScript · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/441777523/gemini-local-master-hub) · [官网](https://wool.softsky.site/?sort=new) · 个人维护 · 中文 README

**让 Gemini 等云端 AI 经 MCP 操控本地电脑的 53 工具服务**

以 MCP 服务器形式运行的本机服务（v2.11.2）：把 53 个本地工具（9 大功能组）通过远程 MCP 链接接入 Gemini 网页/桌面/手机端，并支持为 Meta Muse、Today、Manus Cue、Claude、ChatGPT 等云端 AI 各开独立入口。功能覆盖批量文件读写与改动自动回滚、持久中文终端、Chrome 调试与浏览器操控、Win32 桌面控制与离线识字、向本机 Claude Code/Codex/Gemini CLI 等派单，以及本机 Mission Control 控制面板（OAuth 2.1 PIN、目录白名单、审计日志）。支持 Windows/macOS/Linux，本地面板限回环访问。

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

- 53 个本地工具按 9 大功能组开关，经远程 MCP 供云端 AI 调用
- 多云端 AI（Gemini/Muse/Today/Cue/Claude/ChatGPT）独立链接接入并各自勾选工具
- 反向派单：ask-gemini-mcp 让 Antigravity 把重活派给本机 Gemini Desktop
- 本机 Mission Control 面板：权限中心、资源锁、审计日志与一键熔断

## 适用场景

- 在手机或网页版 Gemini 里直接读写本机代码并跑测试
- 让云端 AI 操作浏览器和桌面软件完成自动化任务
- 把本机多个 AI 编码工具编排成派单流水线

## 场景标签

`浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L52: **Gemini Local Master Hub（v2.11.2）** 原生支持 **Windows / macOS / Linux**，装在自己电脑上就能把 **53 个本地工具（9 大功能组）** 安全接进 Gemini，同
> L91: |**Gemini（网页版 / 桌面端 / 手机端）**|远程 MCP（主力推荐）|默认链接粘贴进 Gemini「关联应用」就能直连；电脑开对话后手机 App 也能继续用，手机浏览器网页版可直接新开对话 ✅|
> L98: |**本地 IDE / 桌面端（Cursor / Claude Desktop / VS Code / Antigravity）**|标准本地模式（`--stdio`）|一行命令 `npx -y gemini-local-mast

## 星数曲线

```mermaid
xychart-beta
    title "441777523/gemini-local-master-hub 星数(近 16 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 0 --> 188
    line [3, 6, 20, 61, 72, 95, 109, 115, 125, 130, 134, 137, 146, 150, 163, 172]
```

2026-12-04 3 → 2026-12-21 172（+169）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `7aa8db411aae` · [字段定义](../../DATASET.md)*
