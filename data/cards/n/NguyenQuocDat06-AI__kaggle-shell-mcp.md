# NguyenQuocDat06-AI/kaggle-shell-mcp

⭐ 47 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/NguyenQuocDat06-AI/kaggle-shell-mcp) · 个人维护

**MCP 服务器：把 Kaggle 免费 GPU 变成 AI Agent 的远程终端**

通过 MCP 协议将 Kaggle 免费的 12 小时 GPU 会话封装为远程终端与后台任务运行器，供 Claude Desktop、Cursor 等 AI Agent 客户端调用。提供 13 个 MCP 工具（执行 shell、后台作业管理、文件同步、离线竞赛批处理、配额查询），并附带 Rust 编写的 60-FPS TUI，可实时查看 shell、GPU 遥测与双面板文件管理。依赖 Kaggle 账号与每周 30h GPU 配额，会话受 12h 上限看门狗约束。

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

- 13 个 MCP 工具：PTY 执行、后台作业 spawn/logs/kill、文件 push/pull、离线批处理
- 最多并行 2 个 GPU VM（4×T4=60GB VRAM），支持 T4/L4/H100/TPU 等加速器选项
- 11h40m 安全看门狗：提前 SIGTERM 刷新 checkpoint，保证 /kaggle/working 快照持久化
- Rust TUI 提供实时 shell、GPU/VRAM/温度遥测与双面板文件管理

## 适用场景

- 让 AI Agent 在 Kaggle 免费 GPU 上远程执行训练脚本与调试命令
- 提交 Kaggle 竞赛的离线批处理并自动收集 submission.csv
- 在 TUI 中实时监控 GPU 遥测、编辑远程文件与查看训练日志

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **Turn free 12h Kaggle GPUs into multi-slot live remote terminals, dual-panel file workbenches, and offline competit
> L42: - **Zero-Setup Prebuilt Binary Auto-Download (`x86_64` & `ARM64`)**: Running `kgsh ui` after `pip install kaggle-sh

## 星数曲线

```mermaid
xychart-beta
    title "NguyenQuocDat06-AI/kaggle-shell-mcp 星数(近 9 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07"]
    y-axis "stars" 35 --> 48
    line [36, 40, 41, 43, 44, 45, 46, 47, 47]
```

2026-11-26 36 → 2026-12-07 47（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `3c86d1b61e09` · [字段定义](../../DATASET.md)*
