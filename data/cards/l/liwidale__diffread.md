# liwidale/diffread

⭐ 4 · Rust · MIT · 推送 2026-12-07 · [GitHub](https://github.com/liwidale/diffread) · 个人维护

**为编码 Agent 本地文件读取去重，省 token 且不破坏 KV cache**

以本地代理与 hook 形式运行的 Rust CLI：拦截 16 种编码 Agent 的重复文件读取，将未变更文件替换为 stub、已编辑文件替换为带行号的 unified diff，同时按 tool_use_id 记账逐字节复现历史轮次，保证 provider KV cache 前缀不被破坏。支持 Anthropic Messages、OpenAI Responses/Chat Completions、Google Gemini 四类 API 路由，提供交互式菜单、diffread doctor 诊断、bench 基准与 Web 检查器。通过安装脚本或 cargo 从源码安装，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- KV-cache 安全的 append-only 替换机制（per-session ledger 按 tool_use_id 复现历史轮次）
- 支持 16 种编码 Agent：hook + 零缓冲流式代理两种接入方式
- 内置护栏：跳过短文件/二进制文件、diff 超 38% 回退全量、循环打断器
- Web 检查器与 diffread bench 本地 A/B 基准验证节省与 KV 前缀完整性

## 适用场景

- 使用 Claude Code/Codex/Cursor 时降低格式化、切分支后的重复读文件 token 开销
- 长会话频繁触发 compaction，希望减少重复 token 推送
- 需要本地验证 KV cache 命中与节省比例的场景

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L15: Coding agents re-read the same source files across turns after running formatters, linters, tests or branch switche
> L147: - **Support for 16 coding agents over one local binary.** Routes Anthropic Messages, OpenAI Responses, OpenAI Chat

## 星数曲线

```mermaid
xychart-beta
    title "liwidale/diffread 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-15", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-09 3 → 2026-12-26 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `6ab7eca3a837` · [字段定义](../../DATASET.md)*
