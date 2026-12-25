# doveide/dove

⭐ 24 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/doveide/dove) · [官网](https://doveide.com/) · 组织维护

**内置多 Agent 团队的原生 GPU 代码编辑器**

用 Rust 编写、GPU 渲染的桌面 IDE，含 Code/Agents/Changes/Run 四个视图。内置 Flock agent 系统：由 lead 规划任务、拆分给多个专职 worker 并行执行，支持在可视化 Flows 画布上以节点图编排团队，每个编辑以 PR 式 diff 逐 hunk 审查。可接入 95+ AI 提供商（API key、订阅登录或本地服务器），无需注册账号。提供 Windows/macOS/Linux 安装包，也可从源码构建；macOS ARM64 需 macOS 11+，Windows 需 10 (1703)+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Flock 多 agent 编排：任务看板、实时 transcript、费用追踪与 Guards 异常监视
- Flows 可视化画布编排 agent 团队，flows 可提交到 .dove/flows 与仓库共享
- 接入 95+ AI 提供商，含本地 Ollama/llama.cpp 与 OpenAI 兼容端点
- 内置 DAP 调试器、8 个测试运行器、SSH/WSL 远程项目与 MCP 服务器支持

## 适用场景

- 让多 agent 团队并行完成功能开发并逐 hunk 审查改动
- 在编辑器内统一跑构建、测试、调试并一键交给 agent 修复
- 用本地模型端点做 AI 辅助编码，不上传凭据到第三方
- 通过 flock CLI 在终端里复用同一 agent 运行时

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L28: **dove** is a native desktop IDE written in Rust and rendered on the GPU. Four focused views — **Code**, **Agents**
> L30: Its built-in agent system, **Flock**, plans a task, splits parallel work across specialist workers, runs your build
> L108: Open **Settings › AI and models** (`Ctrl+,`) to connect any of **95+ providers** — Claude, ChatGPT, GitHub Copilot

## 星数曲线

```mermaid
xychart-beta
    title "doveide/dove 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 26
    line [4, 8, 10, 11, 13, 15, 18, 19, 21, 23, 24, 24]
```

2026-12-03 4 → 2026-12-25 24（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `dbb20cfe9524` · [字段定义](../../DATASET.md)*
