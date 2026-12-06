# DicSeek/gemlatch

⭐ 59 · Rust · MIT · 推送 2026-12-05 · [GitHub](https://github.com/DicSeek/gemlatch) · 个人维护 · 中文 README

**把 Gemini 网页端变成本地编码代理或零令牌子代理的 Rust 网关**

GemLatch 是一个单二进制 Rust 网关，通过 Google 官方 Developer Mode（Streamable HTTP MCP）把 Gemini 网页端接入本地开发流程：默认暴露 8 个沙箱化工具，支持两阶段原子补丁与 .mcp-trash/ 一键回滚、工作区毫秒级热切换、只读侦察（workspace_snapshot/code_search 等）与 verify-on-write 校验。两种模式：在 Gemini 网页中直接 @ 启用的本地编码代理；或让 Claude Code/Cursor/Antigravity 通过 delegate 任务总线编排 Gemini 作为子代理，等待期不消耗主代理令牌。限制：需 Google Developer Mode 前提条件（英文界面、美国区账号、个人账号等）及公网 HTTPS 隧道。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制 Rust 实现，零运行时依赖，支持任意语言代码库
- 默认 8 个沙箱化工具 + 原子补丁与 .mcp-trash/ 一键回滚
- 子代理模式等待期 0 主代理令牌，仅返回 ≤3KiB JSON 报告
- 基于 Google 官方 Custom MCP Apps，官方 Allow/Deny 确认卡片

## 适用场景

- 把已有的 Gemini 网页额度用于本地多文件代码编辑
- 让 Claude Code/Cursor 把仓库探索类任务派发给 Gemini 子代理
- 需要在编辑代码出错时快速回滚到补丁前状态

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: > **Turn Gemini Web into your local Coding Agent — or a 0-token-wait subagent for Claude Code, Cursor & Antigravity
> L21: - **Zero Plugins · 100% Official Native MCP · Compliance-First**: Connects directly to Google's official Developer 
> L34: > - `--enable-delegate` (or `enable_delegate = true`): enables the local task bus and 2 delegation tools (`get_pend

## 星数曲线

```mermaid
xychart-beta
    title "DicSeek/gemlatch 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 9 --> 63
    line [13, 26, 42, 49, 59]
```

2026-12-02 13 → 2026-12-06 59（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `a4b97ffb4a7f` · [字段定义](../../DATASET.md)*
