# NguyenQuocDat06-AI/kaggle-shell-mcp

⭐ 47 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/NguyenQuocDat06-AI/kaggle-shell-mcp) · 个人维护

**把 Kaggle 免费 GPU 变成 AI Agent 可用的远程终端**

一个通过 MCP 协议向 AI Agent 暴露 Kaggle 免费 GPU 的工具：提供 17 个 MCP 工具与 3 资源、3 提示词，支持交互式 shell、后台任务运行、文件双面板管理、分块传输、竞赛提交与配额检查；通过 direct/cloudflare/tailscale/iroh/batch-run 五种传输模式连接 Kaggle 内核，最长支持 12 小时无人值守运行。附带 Rust 编写的 TUI 界面。面向需要远程 GPU 执行训练与脚本任务的 AI Agent 用户，凭 Kaggle 账号凭据使用，受每周 GPU/TPU 配额限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 17 个带注解的 MCP 工具，覆盖 shell、任务、文件与竞赛提交
- 5 种传输模式（direct/cloudflare/tailscale/iroh/batch-run）与队列重试
- 16 MiB SHA-256 分块传输，多 GB checkpoint 流式上传
- Rust TUI 提供 GPU/VRAM/RAM 实时遥测与双面板文件管理

## 适用场景

- 让 Claude Desktop/Cursor 等 MCP 客户端调度 Kaggle GPU 跑训练任务
- 在 Kaggle 12 小时会话内运行竞赛离线提交流程
- 通过自然语言 Agent 远程执行 bash 命令并查看日志

## 场景标签

 · 领域:AI Agent 基础设施/开发工具

## 证据(README 行号)

> L3: **Turn free 12h Kaggle GPUs into multi-slot live remote terminals, dual-panel file workbenches, and offline competit
> L44: - **MCP 2026 Native (17 Annotated Tools, 3 Resources, 3 Prompts & Submission Gatekeeper)**: Inspect remote files (`

## 星数曲线

```mermaid
xychart-beta
    title "NguyenQuocDat06-AI/kaggle-shell-mcp 星数(近 9 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-12"]
    y-axis "stars" 35 --> 48
    line [36, 40, 41, 43, 44, 45, 46, 47, 47]
```

2026-11-26 36 → 2026-12-12 47（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `b7d86e190062` · [字段定义](../../DATASET.md)*
