# manifatura/manifatura

⭐ 6 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/manifatura/manifatura) · [官网](https://manifatura.dev) · 组织维护

**Rust 库：在自己的程序中构建 agent 循环**

一个 Rust 库，用于把 agent 构建进自己的程序：提供 agent 循环、16 个点的类型化 hook，以及以树结构保存的会话。用户自带模型、UI 与策略；库运行循环本身。不包含目录格式、服务器或独立 CLI，agent 以 Rust 值形式在 main.rs 中构建。核心拆分为多个 crate（loop/hooks、actions、kit、tools、providers、mcp、sandbox 等），通过 cargo 发布。需要 Rust 1.91+；本地命令运行目前支持 Linux 和 macOS。项目处于 0.x 阶段，API 可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 循环内 16 个点的类型化 hook，kit 中的 hook 为可读取、复制、替换的普通函数
- 会话以树结构保存在自选 store，支持恢复、分支与按需压缩
- 支持 OpenAI、Anthropic、OpenRouter、llama.cpp 及其他 OpenAI 兼容服务器，或自定义 Provider
- 工具经 Env 执行：本地、沙箱（Seatbelt/bubblewrap）或远程机器，含 MCP 工具接入

## 适用场景

- 在自己的 Rust 程序中嵌入带工具调用的 agent 循环
- 为 agent 添加审批、重试、步数限制等自定义策略
- 构建需要会话分支、恢复与跨重启持久执行的多 agent 应用

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: manifatura is a small Rust library for building agents into your own programs: a loop, typed hooks, and sessions kep
> L9: The loop decides nothing a hook could decide. Approvals, retries, step limits and compaction are hooks you add, and 

## 星数曲线

```mermaid
xychart-beta
    title "manifatura/manifatura 星数(近 4 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 7
    line [3, 5, 6, 6]
```

2026-12-27 3 → 2027-01-01 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `b29f17c12c45` · [字段定义](../../DATASET.md)*
