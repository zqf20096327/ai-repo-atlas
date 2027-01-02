# ozodbekyusupoff/tokwisp

⭐ 3 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/ozodbekyusupoff/tokwisp) · [官网](https://tokwisp.web.app) · 个人维护

**本地 token 优化器：为 AI 编码 agent 压缩工具输出**

以规则（非模型）方式在 agent 的命令输出送入模型前进行压缩，保留错误、路径、行号与退出码，原文完整存储并可通过 tw expand 恢复，输出确定性可复现。通过 hook/wrapper 接入 Claude Code、Codex CLI、Copilot、OpenCode、Gemini CLI、Cursor，另提供代码工具（outline/symbol/search）、MCP server、统计与本地 dashboard。支持 net savings 计算与 fail open 行为。部分 agent 集成为实验状态；Claude Code 默认不压缩失败命令输出。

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

- 规则式压缩：同输入同输出，可逆且原文先存储
- 接入 6 个编码 agent，含 MCP server、skill 与状态行
- 无遥测、无账号、无服务器，凭证格式在存储前被替换
- 内置 benchmark 以精确分词器测量并校验关键行保留

## 适用场景

- 降低编码 agent 会话的 token 消耗与 API 等效成本
- 保持错误信息可见的同时缩短冗长测试/构建输出
- 通过本地 dashboard 查看 agent 命令的压缩统计

## 场景标签

 · 领域:开发者工具/LLM 基础设施

## 证据(README 行号)

> L3: TokWisp shortens noisy tool output before your coding agent's model reads it.
> L85: - **Rules, not a model.** The same input always gives the same output.
> L91: It also has code tools (outline, symbol, search) on the command line and as an MCP server, a skill, a status line f

## 星数曲线

```mermaid
xychart-beta
    title "ozodbekyusupoff/tokwisp 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `7106fcbf3cea` · [字段定义](../../DATASET.md)*
