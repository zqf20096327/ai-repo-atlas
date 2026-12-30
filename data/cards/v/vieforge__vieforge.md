# vieforge/vieforge

⭐ 12 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/vieforge/vieforge) · [官网](https://vieforge.dev) · 个人维护 · 中文 README

**三层混合 Agent Harness：本地运行时压缩云 Agent Token 消耗**

基于 MCP 与 SKILL.md 标准的三层混合执行框架：Tier 1 由云 Agent（Claude Code/Cursor 等）负责架构与审查，Tier 2 用 Python 标准库 + SQLite WAL 做检查点、去重与日志裁剪，Tier 3 将短上下文批处理卸载到 Ollama 本地 7B–8B 模型或受限付费 API。提供 token 节省基准脚本、8 GB 显存 OOM 防护、多项目并发锁与花费账本；核心为 100% Python 标准库，MIT 许可，支持 Windows/macOS/Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层架构：云模型负责复杂编码，本地模型处理 <4K 上下文批处理任务
- SQLite WAL 检查点支持中断任务恢复，不重复支付云 API 费用
- 纯 Python 日志压缩工具裁剪 CI/pytest 日志
- 一键为 Antigravity/Claude Code/Cursor/Cline 等安装 three-tier-orchestrator 技能并生成 MCP 配置

## 适用场景

- 把批量文档抽取/分类任务从云 API 卸载到本地模型
- 压缩 CI/pytest 噪声日志减少喂给云 Agent 的 token
- 批处理作业崩溃后从 SQLite 检查点恢复继续执行
- 在多项目并行工作区中安全共享本地 GPU 与 Ollama

## 场景标签

`多智能体` `编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L18:  VieForge — 3-Tier Hybrid AI Agent Harness
> L23: Turn any consumer workstation into a **checkpointed, budget-guarded, multi-project AI execution harness**. VieForge
> L129: Run `vieforge install-skill --target all` (or target a specific IDE such as `--target codeium`, `--target claudeco

## 星数曲线

```mermaid
xychart-beta
    title "vieforge/vieforge 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-30"]
    y-axis "stars" 10 --> 13
    line [11, 12, 12]
```

2026-12-01 11 → 2026-12-30 12（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `459952798388` · [字段定义](../../DATASET.md)*
