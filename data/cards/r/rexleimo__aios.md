# rexleimo/aios

⭐ 64 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/rexleimo/aios) · [官网](https://cli.rexai.top/) · 个人维护 · 中文 README

**给编程 agent 客户端加本地控制层的桌面控制台**

桌面端、本地优先的编程 agent 控制平面：在用户已有的编程客户端（Codex CLI、Claude Code、Gemini CLI 等十余种）之上叠加项目记忆（ContextDB）、工作流路由（direct/guarded/planned）、多 agent 团队与可中断续跑的任务编排，并记录命令、退出码、哈希与测试输出作为交付证据。所有配置写入需经预览与确认。依赖 Node.js 24 LTS、Git，macOS/Windows/Linux 提供安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ContextDB 本地拉取式项目记忆，跨会话保存决策与约束
- 任务按 direct/guarded/planned 路由并匹配控制面
- 多 agent 并行与可恢复的 overnight 长任务
- 每次受控运行在 .aios/ 下留存验证证据

## 适用场景

- 跨会话继续一个复杂编程项目而不丢上下文
- 并行拆分独立子任务并保留断点续跑
- 交付前收集命令与测试证据核验变更

## 场景标签

`编码 Agent` `Agent 记忆` `多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L10: > **AIOS is a desktop-first, local-first control plane for coding agents.**
> L15: AIOS works with Codex CLI, Claude Code, Gemini CLI, OpenCode, Hermes, Grok Build, WorkBuddy, Pi, ZCode, and Qoder. 

## 星数曲线

```mermaid
xychart-beta
    title "rexleimo/aios 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-16", "2027-01-01"]
    y-axis "stars" 61 --> 65
    line [62, 63, 64, 64]
```

2026-12-02 62 → 2027-01-01 64（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `6e6e905f1847` · [字段定义](../../DATASET.md)*
