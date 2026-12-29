# g0GobliN/sutra

⭐ 4 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/g0GobliN/sutra) · [官网](https://sutra-alive.vercel.app/docs) · 个人维护

**编码 Agent 的 token 成本压缩层：缩减发送内容并可精确还原**

SUTRA 位于 Agent 与模型之间，对请求中的工具输出、历史、指令与工具目录做确定性进程内压缩，被裁剪的预览通过 sutra_restore 按字节精确还原，补丁与 diff 不改写、fail-open 设计在出错时返回原始内容。提供 off/balanced/aggressive/beast 四档压缩力度、交互式 dashboard 与 uninstall，按加权 token 成本（含缓存）评估方案。以 pip 包与一键安装脚本分发，自动接线检测到的 Agent 宿主，需 Python 3.11+。README 附带基于固定 fixture 与 8 段 Hermes 会话的测量表。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 压缩内容经 sutra_restore 按字节精确还原（fixture 检验 24/24）
- 四档压缩力度：off/balanced/aggressive/beast
- fail-open：无效输入或内部错误时原样返回，进程内确定性运行
- 一个引擎覆盖多个宿主：Claude Code、Codex CLI、Hermes、MCP、HTTP 代理等

## 适用场景

- 降低编码 Agent 长会话的工具输出与历史 token 开销
- 为多个 Agent 宿主统一配置一套请求压缩策略
- 需要被裁剪内容可精确找回的工具结果管理

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7:  SUTRA sits between your agent and the model, shrinks what it sends — tool outputs, history, instructions, tool cata
> L41:  Works with Claude Code · Codex CLI · OpenCode · Hermes · DeepSeek Harness · OpenClaw · MCP · HTTP proxy · CLI
> L92: |**One engine, many hosts**|Shared core and policy across Hermes, OpenCode, Claude Code, Codex CLI, DeepSeek Harnes

## 星数曲线

```mermaid
xychart-beta
    title "g0GobliN/sutra 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-29"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-26 3 → 2026-12-29 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3bec6ca6343d` · [字段定义](../../DATASET.md)*
