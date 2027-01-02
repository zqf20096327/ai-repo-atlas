# beibeiweb/ai-dispatch

⭐ 3 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/beibeiweb/ai-dispatch) · 个人维护 · 中文 README

**调用 Claude Code/Codex/DSH 等 AI CLI 的调度技能**

零依赖的 Node.js 单脚本调度器加一个手动调用技能：统一调用外部 AI CLI，并在每次命令中显式指定工具、模型与推理力度。内置 claude、codex、dsh 三种适配器，可在本地配置文件中扩展自定义适配器与锁定策略。处理 stdin 关闭、超时进程树清理、跨平台终止、CJK/引号转义等脚本化调用问题，提供 --doctor/--list/--dry-run 自诊断与六类退出码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 claude/codex/dsh 适配器，可在配置中扩展 grok、qwen 等自定义 CLI
- 每次调用显式固定模型与推理力度，支持默认值与策略锁定
- 处理 stdin、超时进程树清理、跨平台（Windows/macOS/Linux）终止
- --doctor/--list/--dry-run 自诊断与结构化退出码

## 适用场景

- 在一个编码 agent 中调用另一个 AI CLI 做第二意见或重任务
- 自动化脚本中可预测地调用 AI CLI 并管理超时与进程清理
- 按成本或可复现性需求锁定每次调用的模型与推理力度

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: A lightweight, **zero-dependency**, cross-platform AI CLI dispatcher and **single manual skill** (`/ai-dispatch`) th
> L17: `ai-dispatch` solves all of these in one small Node.js script (`scripts/dispatch.mjs`, Node ≥ 20, zero npm dependen
> L28: - **Built-in adapters**: `claude`, `codex`, `dsh`.

## 星数曲线

```mermaid
xychart-beta
    title "beibeiweb/ai-dispatch 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `8b5161d6a310` · [字段定义](../../DATASET.md)*
