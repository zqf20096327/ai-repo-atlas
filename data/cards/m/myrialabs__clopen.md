# myrialabs/clopen

⭐ 77 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/myrialabs/clopen) · [官网](https://clopen.myrialabs.dev) · 组织维护

**面向 AI 编码 agent 的一体化工作区，统一管理多引擎会话**

基于 Bun.js 的自托管 Web 工作区，为 Claude Code、OpenCode、Codex、Copilot、Qwen Code、Pi、Cline、Grok Build 等 AI 编码引擎提供统一界面：每个会话可切换引擎与账号、调节推理等级。工作区内置多标签终端、Git 管理、浏览器实时预览、数据库客户端、类 Git 的检查点回滚、远程设备访问与 Cloudflare Tunnel。引擎按需安装到 ~/.clopen 目录，凭据以 AES-256-GCM 加密存储。需 Bun.js v1.2.12+，通过 npm 全局安装或 Docker 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多引擎/多账号管理，按会话切换并同步到各设备
- 内置终端、Git、浏览器预览、数据库客户端（含 SSH 隧道）
- MCP 连接器：浏览官方注册表、OAuth 接入、按引擎控制工具暴露
- 类 Git 的多分支检查点回滚，不影响实际 git 历史

## 适用场景

- 在手机/平板上远程查看和操控服务器上的 AI 编码会话
- 同时使用多个 AI 编码引擎并按项目/账号切换
- 为本地开发服务器一键生成 HTTPS 公网链接分享给他人

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: All-in-one workspace for AI coding agents — Claude Code, OpenCode, Codex, Copilot, Qwen Code, Pi, Cline, and Grok B
> L45: - **Multi-Engine Support** — Switch between Claude Code, OpenCode, Codex, GitHub Copilot, Qwen Code, Pi, Cline, and
> L67: - Bun.js v1.2.12+

## 星数曲线

```mermaid
xychart-beta
    title "myrialabs/clopen 星数(近 8 点)"
    x-axis ["2026-11-30", "2026-12-10", "2026-12-17", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-29"]
    y-axis "stars" 65 --> 78
    line [66, 67, 68, 69, 74, 76, 77, 77]
```

2026-11-30 66 → 2026-12-29 77（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c372bed138a7` · [字段定义](../../DATASET.md)*
