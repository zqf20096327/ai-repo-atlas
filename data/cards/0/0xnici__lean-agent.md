# 0xnici/lean-agent

⭐ 3 · Shell · MIT · 推送 2026-12-21 · [GitHub](https://github.com/0xnici/lean-agent) · 个人维护

**跨平台 AI agent 架构起步套件：控制上下文膨胀与 token 开销**

面向任意 AI agent（Muse、Hermes、Claude Code、Codex、Cursor、OpenClaw 或自定义配置）的架构起步套件，通过始终在线的核心文件（<22 KB）、按前缀加载的域记忆（每域 <8 KB）、.agentignore 噪声过滤与 knowledge/ 冷归档按需加载来管理上下文。机制包括反谄媚记录、冷怀疑校验器、每轮 token 预算与熔断器、200 行输出压缩上限，并引用公开研究文献作为设计依据。通过唯一选中的 per-agent 适配器安装，未选中适配器不复制。安装支持 Linux/macOS 与 Windows（WSL/Git Bash）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一来源核心始终在线 <22 KB，域记忆 <8 KB 按前缀加载
- 反谄媚记录与冷怀疑校验器（VALID/NEEDS MORE PROOF/DROP）机制
- 每轮 token 预算与熔断器（circuit-breaker.sh），含重试上限与硬超时
- per-agent 薄适配器机制，未选中适配器零字节复制

## 适用场景

- 为 Claude Code/Codex/Cursor 等工具配置统一的 agent 行为规则
- 控制长会话中的上下文膨胀与 API 花费
- 抑制 agent 谄媚与幻觉行为

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: A Day-1 and migration-safe Starter Kit for **any AI agent** (Muse, Hermes, Claude Code, Codex, Cursor, OpenClaw, or
> L79: The installer selects **exactly one** adapter. Unselected adapters are never copied and add zero bytes. Adapters co

## 星数曲线

```mermaid
xychart-beta
    title "0xnici/lean-agent 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-23"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-23 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `9fa75b8bed66` · [字段定义](../../DATASET.md)*
