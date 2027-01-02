# hadagaga/FinalHalo

⭐ 19 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/hadagaga/FinalHalo) · 个人维护 · 中文 README

**面向开发者的 Go 长时自主任务 agent 运行框架**

以单个静态 Go 二进制（零 CGO、纯 Go SQLite）提供的 agent harness，用于长时间自主运行的软件工程与自动化任务。核心机制：KV 缓存优先的上下文管理（MicroCompact 按容量折叠 + AutoCompact 归档，保持 prompt 前缀稳定以获得高 KV 缓存命中率）、按总 token 与墙钟时间约束根任务的确定性预算、异步子 agent 使用隔离的 token/时间租约。提供 Bubble Tea TUI 与可脚本化的 run --json CLI 双入口，SQLite 持久化与 JSONL 审计日志。README 明确提示无内置沙箱与权限隔离，要求在隔离容器/VM 中运行。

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

- KV 缓存优先的上下文管理：MicroCompact + AutoCompact 保持 prompt 前缀稳定
- 按总 token 与墙钟时间的确定性预算，子 agent 使用隔离租约
- TUI 与 run --json CLI 双入口，SQLite 持久化 + JSONL 审计日志
- 单个静态 Go 二进制，零 CGO，纯 Go SQLite

## 适用场景

- 让 agent 长时间自主完成软件工程与数据处理任务
- 需要控制长时运行成本与上下文压缩的 agent 编排
- 在隔离容器内以脚本方式批量运行 agent 任务

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3:  A thin, KV-cache-first Go agent harness for long-running autonomous tasks.
> L23: |**Thin Harness**|Single static Go binary (zero CGO, pure-Go SQLite). Minimal prompt overhead—let the model drive t

## 星数曲线

```mermaid
xychart-beta
    title "hadagaga/FinalHalo 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 16 --> 20
    line [17, 19, 19]
```

2026-12-30 17 → 2027-01-02 19（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `f00848a44db5` · [字段定义](../../DATASET.md)*
