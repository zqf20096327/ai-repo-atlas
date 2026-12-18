# sx4im/replaylens

⭐ 4 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/sx4im/replaylens) · [官网](https://www.npmjs.com/package/replaylens) · 个人维护

**本地 DevTools：检查 Claude Code 等编码 agent 会话日志与 token 浪费**

本地运行的编码 agent 会话检查工具：解析 Claude Code 与 OpenAI Codex CLI 生成的 JSONL 日志（只读、绑定 127.0.0.1），提供时间线浏览、逐步文件 diff 回放、四类浪费检测（重复读取、失败重试循环、长无编辑段、超大工具输出）及去重后的 token/USD 成本计算；`check` 命令可在 CI 中作为门槛使用，`export` 生成自包含离线 HTML。要求 Node.js ≥ 20，零外部运行时依赖，无遥测、无出站请求。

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

- 常量内存流式解析 100MB+ JSONL，虚拟化 50,000+ 步时间线
- Diff Scrubber 从记录的读取/编辑/写入/apply_patch 重构任意步骤的文件状态
- 四类浪费检测器与 `replaylens check --fail-on` CI 门禁
- 离线自包含 HTML 导出，支持 --redact-paths 与路径脱敏

## 适用场景

- 回放并检查 Claude Code 会话里 agent 实际改了哪些文件
- 在 CI 中审计 agent 会话的 token 浪费并按阈值失败
- 导出脱敏的离线 HTML 回放分享给同事
- 按 Claude/OpenAI 定价表核对会话 token 成本

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5:  Local DevTools for Claude Code, OpenAI Codex CLI, and coding agents. Inspect 100 MB JSONL timelines, scrub file dif
> L60: Coding agent transcripts are multi-megabyte JSONL files mixing tool calls, tool results, wire metadata, and duplica
> L211: - `packages/core`: Streaming JSONL reader, `AgentAdapter` interface (Claude Code + OpenAI Codex CLI), pricing calc

## 星数曲线

```mermaid
xychart-beta
    title "sx4im/replaylens 星数(近 3 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-18"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-13 3 → 2026-12-18 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `4eaed603adaf` · [字段定义](../../DATASET.md)*
