# dimetron/pi-go

⭐ 246 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/dimetron/pi-go) · [官网](https://pi-go.sh) · 组织维护

**终端里的 AI 编码代理：沙箱工具+子代理+LSP**

基于 Google ADK Go 构建的终端编码代理，以 TUI 和 CLI 两种方式运行。接入 Anthropic、OpenAI、Gemini、Mistral、xAI、Azure、OpenRouter、OpenCode 与 Ollama 等多类 LLM 提供方；工具在项目目录内沙箱执行（os.Root 限制），集成 Go/TS/Python/Rust/Java 的 LSP，内置进程级子代理系统与 JSONL 会话持久化。通过 API key 或本地 Ollama 实例驱动，提供安装脚本、Nix flake、预编译二进制与源码构建多种安装途径，发布物附带 Sigstore 证明与 SBOM。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多提供方接入：按模型名前缀路由，API key 经环境变量或 pi setup 向导配置
- 工具沙箱：read/write/edit/shell/grep/find/tree/git 全部限制在项目目录
- 进程式子代理系统（explore/plan/reviewer 等六种）与 Memory Palace 四层记忆（SQLite FTS5/BM25）
- pi verify 基于 GitHub attestations 与 Sigstore 校验运行中二进制的来源

## 适用场景

- 在终端里用自然语言驱动代理完成代码编辑、提交与审查
- 接入本地 Ollama 实例离线运行编码代理
- 通过 RPC server 与 IDE/编辑器集成
- 给 Claude Code 兼容插件市场安装技能包并做安全审计

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L12: A terminal-based coding agent built on Google ADK Go. It connects to multiple LLM providers, runs
> L20: - **Sandboxed tools** — read, write, edit, shell, grep, find, tree, and git operations. All tools are restricted to
> L24: - **Subagents** — Process-based multi-agent system with types: explore, plan, designer, reviewer, task, quick_task

## 星数曲线

```mermaid
xychart-beta
    title "dimetron/pi-go 星数(近 15 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 231 --> 247
    line [232, 234, 235, 236, 237, 238, 239, 240, 241, 242, 243, 245, 244, 246, 246]
```

2026-12-02 232 → 2026-12-31 246（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `89f49188f16c` · [字段定义](../../DATASET.md)*
