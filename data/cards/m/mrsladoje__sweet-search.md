# mrsladoje/sweet-search

⭐ 121 · JavaScript · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/mrsladoje/sweet-search) · [官网](https://www.npmjs.com/package/sweet-search) · 个人维护

**为 AI 编码代理提供本地代码搜索的 CLI 工具**

面向 Claude Code、Codex、opencode 等编码代理的本地代码检索工具，提供 search/grep/find/semantic/trace/read 六个工具，并可通过 npm 全局安装后写入各代理的配置目录（.claude/.codex/.opencode）与规则文件。索引一次后由守护进程随编辑增量更新，嵌入模型本地运行（Metal/CUDA/CoreML 或 WASM/JS 回退），README 声明无 API key、无云依赖。支持可选 MCP 服务器（8 个工具）、repo-map 子代理简报与 50+ 编程语言。Windows 需 WSL2，无原生版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六工具：search、grep、find、semantic、trace、read，另有 8 工具 MCP 服务器
- 一次索引后守护进程增量更新，含未提交改动
- 模型全部本地运行，无 API key、无云依赖
- init 支持 Claude Code/Codex/opencode 专属配置写入与 AGENTS.md/GEMINI.md/Cursor 规则生成

## 适用场景

- 让 Claude Code/Codex 会话使用本地索引检索大型仓库代码
- 不希望代码离开本机的代理编码环境
- 为子代理生成按 token 预算裁剪的 repo-map

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: sweet-search — local code search for AI coding agents
> L5: Six fast, purpose-built tools made for *Claude Code*, *Codex* & friends 👀
> L126: The CLI is the default contact surface. To also register the MCP server, run

## 星数曲线

```mermaid
xychart-beta
    title "mrsladoje/sweet-search 星数(近 10 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-19", "2026-11-30"]
    y-axis "stars" 39 --> 128
    line [50, 52, 53, 46, 114, 116, 119, 120, 121, 121]
```

2026-10-28 50 → 2026-11-30 121（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `12118f17858d` · [字段定义](../../DATASET.md)*
