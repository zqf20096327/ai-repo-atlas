# buildoak/agent-mux

⭐ 36 · Go · MIT · 推送 2026-12-16 · [GitHub](https://github.com/buildoak/agent-mux) · 个人维护

**从命令行调度 Codex 等 agent CLI 的统一分发层**

Go 编写的 CLI 工具，将 Codex、Claude Code、Gemini CLI 等 agent 命令行工具作为 worker 进行调度：管理 worker profile（markdown+YAML frontmatter 定义）、投递 prompt、处理超时与恢复，每次 dispatch 输出统一 JSON 结果并落盘 meta.json/result.json。支持同步/异步 dispatch、两阶段超时、事件流（NDJSON）、skill 注入与 pattern 钩子。README 声明当前仅支持 Codex 行，其余引擎为 legacy 适配器需自行验证；引擎 CLI 需另行安装，工具本身不捆绑。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 markdown+frontmatter 文件定义 worker profile，无配置文件
- 每次 dispatch 持久化 meta.json 与 result.json，跨超时/进程死亡保留 artifacts
- 支持 --async 异步 dispatch、--recover 续接上下文与两阶段软/硬超时
- 输出统一为单个 JSON 对象，stderr 携带 NDJSON 事件流

## 适用场景

- 让调用方 LLM 通过 CLI 分发任务给 Codex worker 并跟踪进度
- 对仓库执行带超时与恢复的受限代码修改任务（如加重试逻辑并跑测试）
- 以 JSON stdin 形式在脚本或流水线中机器化调用 agent

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L22: 1. **Tool, not orchestrator.** The calling LLM decides what to do. agent-mux handles the how.
> L156: Engine CLIs must be installed separately -- agent-mux dispatches to them, it does not bundle them.
> L6: Dispatch Codex workers from the command line, follow their progress and

## 星数曲线

```mermaid
xychart-beta
    title "buildoak/agent-mux 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2026-11-23 36 → 2026-12-22 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `926410de3554` · [字段定义](../../DATASET.md)*
