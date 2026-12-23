# DivitMittal/ai-nixCfg

⭐ 23 · Nix · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/DivitMittal/ai-nixCfg) · [官网](https://deepwiki.com/DivitMittal/ai-nixCfg) · 个人维护

**为 AI 编码助手提供 Nix home-manager 声明式配置模块**

提供可复用的 Nix home-manager 模块与个人配置，声明式管理一套 AI 开发工具链：agentic 编码助手、LLM CLI、MCP 服务器集成、Talon 语音输入、面向 agent 的终端多路复用器与 token 压缩代理等。通过 flake 提供 nix run/shell/develop 三种临时使用方式，也可作为 flake input 导入单个模块；共享的命令/技能/agent/规则放在纯数据库中，由各工具的生成器渲染为其原生格式。支持 Linux 与 macOS（x86_64/aarch64），部分工具包仅限 aarch64-darwin。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- home-manager 模块导出（codex/crush/herdr/n8n/talon 等），可按需导入
- 纯数据 _common 库一次编辑，由各工具生成器渲染为原生配置格式
- nix run/shell 提供含完整 AI 工具链的临时 shell，不写入用户主目录
- Claude Code PreToolUse 钩子拦截危险路径与 .env 访问，PostToolUse 自动 nix fmt

## 适用场景

- 用 Nix 声明式管理多款 AI 编码助手的安装与配置
- 临时试用整套 AI 工具链而不改动本地环境
- 在 Linux 与 macOS 间复现一致的 AI 开发环境
- 为多个编码助手统一分发共享的命令、技能与规则

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L2:  Nix home-manager modules and personal configurations for AI coding assistants, LLM tools, MCP integrations, voice i
> L15: This repository provides reusable Nix home-manager modules and personal configurations for a complete AI developmen
> L48: |`modules/`|Reusable home-manager modules exported via `flake.homeManagerModules.*`|`import-tree` in `modules/defau

## 星数曲线

```mermaid
xychart-beta
    title "DivitMittal/ai-nixCfg 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-30", "2026-12-05", "2026-12-22", "2026-12-23"]
    y-axis "stars" 19 --> 24
    line [20, 21, 22, 23, 23]
```

2026-11-24 20 → 2026-12-23 23（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `fb544b042253` · [字段定义](../../DATASET.md)*
