# blackwell-systems/claudewatch

⭐ 10 · Go · MIT · 推送 2026-03-06 · [GitHub](https://github.com/blackwell-systems/claudewatch) · 组织维护

**为开发者监控 Claude Code 会话的 AgentOps 命令行工具**

用 Go 编写的 CLI，读取本地 ~/.claude/ 会话数据，对开发中的 AI agent 做运营监控：通过 hooks 推送错误循环、上下文压力、成本激增、漂移等实时提醒，提供 29 个 MCP 工具让 agent 在会话中查询自身指标（项目健康度、漂移信号、历史尝试等），并做摩擦分析、每次提交成本、agent 成功率等事后统计。全程零网络调用，数据存本地 SQLite。提供 Homebrew、二进制下载与源码安装，需 Go 1.26+。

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

- PostToolUse hooks 在会话中自动干预错误循环与漂移
- 29 个 MCP 工具供 agent 中途自查询性能指标
- 摩擦分析、cost-per-commit、agent 成功率与可导出指标
- 纯本地运行：零网络调用、无遥测

## 适用场景

- 监控 Claude Code 会话中的错误循环与卡死状态
- 统计项目摩擦率并优化 CLAUDE.md
- 分析多 agent 工作流的成功率与成本

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L8: **AgentOps for Claude Code.** Real-time monitoring and behavioral intervention for AI agents + post-session analytic
> L31: claudewatch brings AgentOps to the development experience—monitoring Claude Code sessions during your workflow, not
> L60: **All local.** Reads `~/.claude/` files on disk. No network calls. No telemetry.

## 星数曲线

```mermaid
xychart-beta
    title "blackwell-systems/claudewatch 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-05"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-02 10 → 2026-12-05 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `a763673f8a59` · [字段定义](../../DATASET.md)*
