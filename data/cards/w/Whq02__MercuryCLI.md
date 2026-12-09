# Whq02/MercuryCLI

⭐ 89 · TypeScript · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/Whq02/MercuryCLI) · [官网](https://mercury-cli.ai) · 个人维护 · 中文 README

**终端原生 AI 编码 agent 环境，自带调试/LSP/结构化编辑**

在用户自己的 git 仓库内运行的终端原生 AI 编码 agent：读取/修改文件、执行 shell 命令、单步调试并检查结果。内置 85 个模型提供商接入与中途切换、并行会话与跨提供商协作代理（isolated git worktree + 文件租约）、混合 RAG 项目记忆（本地 BGE 嵌入 + BM25）、57 语言 tree-sitter 结构化搜索改写、DAP 调试器。会话结束生成 handoff 笔记，下次会话启动时读取，避免上下文污染。支持 macOS/Linux/Windows，Apache-2.0 开源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 85 个模型提供商，可同时登录并中途切换模型
- 并行会话与跨提供商 crewmates（git worktree 隔离 + 项目文件租约）
- 本地 118 MB BGE 嵌入 + BM25 的混合 RAG 项目记忆
- 57 语言 tree-sitter 结构化搜索/改写与 DAP 调试器

## 适用场景

- 在自己的 git 仓库里让 agent 修 bug、跑测试、单步调试
- 并行开多个会话和模型协作处理任务
- 无密钥网页搜索与 markdown 页面抓取辅助编码
- 通过 CLI 一次性命令或 JSON-RPC 把 agent 接入自动化流程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L38: An agent reads and modifies files, runs shell commands, steps through tests and debuggers and checks the results. Y
> L62: - **85 model providers, `/llmhost` and `/localsetup`:** keep all 85 providers signed in at once, 24 provider famili

## 星数曲线

```mermaid
xychart-beta
    title "Whq02/MercuryCLI 星数(近 8 点)"
    x-axis ["2026-11-10", "2026-11-13", "2026-11-26", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09"]
    y-axis "stars" 25 --> 94
    line [30, 31, 32, 34, 35, 36, 76, 89]
```

2026-11-10 30 → 2026-12-09 89（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `ec662720fa04` · [字段定义](../../DATASET.md)*
