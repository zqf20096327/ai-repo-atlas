# tribgames/mixdog

⭐ 512 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/tribgames/mixdog) · [官网](https://mixdog.ai/) · 个人维护

**编排多模型编程 agent 的桌面应用：主模型规划、廉价模型执行**

Mixdog 是一个桌面编程 agent 编排应用，由主模型负责规划与验证，多个子 agent 并行处理检索、编辑、评审与测试，支持 Git worktree 隔离。内置原生 Rust harness，可为不同角色分配不同模型与推理档位，provider 故障或额度耗尽时自动回退。另提供 token 用量与成本统计、SSH 远程连接与手机扫码接力、常驻 bot 与定时任务、编辑器/终端/Git 集成及 MCP 扩展。桌面端提供 Windows/macOS/Linux 安装包，CLI 需 Node.js 22.19+。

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

- 多 agent 并行：主模型规划验证，子 agent 检索/编辑/评审/测试
- 角色级模型与推理档位配置，provider 停摆时自动回退
- Terminal-Bench 2.1 基准数据与 token/成本实时统计面板
- SSH 远程、手机扫码接力会话、常驻 bot 与 cron 定时任务

## 适用场景

- 让多个子 agent 并行处理一个开发任务并实时跟踪进度
- 按角色搭配订阅账号与 API key 模型，降低 token 成本
- 通过 SSH 或手机接力远程管理长时间运行的 agent 会话

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9:  The all-in-one desktop app to orchestrate multi-model coding agents.
> L37: Run multiple workers in parallel from one prompt and track every step live. A strong lead plans and verifies while 
> L157: - **Subscriptions (OAuth):** OpenAI (ChatGPT / Codex), Anthropic (Claude), Grok, Muse Code, Command Code, OpenCode

## 星数曲线

```mermaid
xychart-beta
    title "tribgames/mixdog 星数(近 26 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 270 --> 524
    line [291, 302, 314, 318, 320, 324, 328, 332, 333, 334, 335, 358, 366, 369, 371, 376, 380, 392, 401, 412, 417, 421, 454, 479, 503, 503]
```

2026-12-04 291 → 2027-01-02 503（+212）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `8edbaeb17507` · [字段定义](../../DATASET.md)*
