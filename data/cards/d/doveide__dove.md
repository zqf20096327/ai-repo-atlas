# doveide/dove

⭐ 23 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/doveide/dove) · [官网](https://doveide.com/) · 组织维护

**内置 agent 团队的原生 Rust 代码编辑器，面向开发者**

用 Rust 编写、GPU 绘制的原生桌面 IDE，内置 agent 团队 Flock：接收任务后可拆分给多个各带模型与角色的 worker 并行工作，运行构建、测试与浏览器验证，产出以 PR 形式呈现的变更供逐行审阅。提供可视化编排的 Flock flows（拖拽节点、分支、循环、预算门控）、真实 Chromium 驱动验证、调试器会话、窗口操作、MCP 与本地 whisper.cpp 语音输入。支持 Claude、ChatGPT、GitHub Copilot、Gemini 等 90+ provider 或本地模型。当前仅支持 Windows 10/11（macOS 安装命令另给出），Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 agent 团队并行写代码、跑测试与浏览器验证，变更以 PR 形式审阅
- Flock flows 可视化编排：拖拽 agent 节点、分支、循环与预算门控
- 接入 90+ provider，可按角色选模型并统计花费；支持本地模型
- 本地 whisper.cpp 语音听写与 MCP 服务器支持

## 适用场景

- 让 agent 团队并行实现一个功能并自动跑测试
- 在画布上编排多 agent 工作流并按预算运行
- 用已有订阅或 API key 驱动 AI 写代码，不另建账号

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L13: dove is a native desktop IDE written in Rust and drawn on the GPU. Its agent, **Flock**, takes a
> L18: It uses the AI you already pay for. Sign in with Claude, ChatGPT, GitHub Copilot, Gemini or any of
> L63: Ask for a feature and the lead agent plans it. When parts can run in parallel it hands them to

## 星数曲线

```mermaid
xychart-beta
    title "doveide/dove 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 3 --> 24
    line [4, 8, 10, 11, 13, 15, 18, 19, 21, 23, 23]
```

2026-12-03 4 → 2026-12-18 23（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `7916639d837d` · [字段定义](../../DATASET.md)*
