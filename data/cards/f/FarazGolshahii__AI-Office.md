# FarazGolshahii/AI-Office

⭐ 7 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/FarazGolshahii/AI-Office) · 个人维护

**AI agent 团队在本地 2D 虚拟办公室协作开发软件**

本地优先的桌面应用：一组自主 AI agent 在等距 2D 办公室地板上分工构建软件，用户可实时观看代码流、中途点击暂停并介入引导、设置美元预算上限。架构为 Rust/Tokio/SQLite 守护进程 + Tauri v2/SolidJS 客户端，工具执行运行在 Wasmtime WASI 沙箱，git 通过 gix worktree 隔离分支并支持撤销。无 API key 时以确定性场景回放端到端运行。提供 Windows x64 release 构建，其他平台需从源码构建（Rust/Node/pnpm/WASI SDK）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- AI agent 团队在等距 2D 办公室地板上实时协作写代码
- Tap on Shoulder 可在 25 ms 内暂停任务并介入引导
- 硬性美元预算上限，触发后干净暂停全部 agent
- Wasmtime WASI P2 沙箱执行工具，gix worktree 隔离分支与撤销

## 适用场景

- 本地观察并引导 AI agent 团队完成软件项目
- 通过预算上限控制 AI 编码的 token 开销
- 在沙箱环境中让 agent 执行文件、git、AST 工具

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Watch, steer, and budget an autonomous AI software team on a local isometric floor.
> L67:   Daemon --> LLM["LLM Router<br/>OpenRouter · Anthropic · Ollama"]
> L82: cargo xtask build-wasm   # compile WASI tools into target/tools/

## 星数曲线

```mermaid
xychart-beta
    title "FarazGolshahii/AI-Office 星数(近 4 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 3 --> 8
    line [4, 6, 7, 7]
```

2026-12-27 4 → 2027-01-02 7（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `d36053a8bfd0` · [字段定义](../../DATASET.md)*
