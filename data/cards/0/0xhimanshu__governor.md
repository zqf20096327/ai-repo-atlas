# 0xhimanshu/governor

⭐ 134 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/0xhimanshu/governor) · [官网](https://github.com/0xhimanshu/governor) · 个人维护

**面向 AI 编码 agent 的上下文治理插件：过滤工具输出、压缩记忆、防漂移**

以 Claude Code 插件（hooks + /governor:* 命令）形式提供上下文治理：当工具输出重复行超过 40% 时压缩、保留唯一数据，另提供紧凑模式、记忆文件压缩（带受保护片段校验与质量回退）、遥测账本与漂移护栏。v0.2.4 起核心行为通过 rules 文件以提示工程方式扩展到 Cursor、Windsurf、Cline、Codex CLI、Gemini CLI、Hermes、DeepSeek 等 8 个 agent，无外部依赖，无需 hooks 或 MCP。安装用 bash install.sh，本地开发用 claude --plugin-dir。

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

- 内容感知工具输出过滤：>40% 重复行才压缩，唯一数据直通
- Claude Code 深度集成（hooks、遥测、5 个 /governor 命令），其余 7 个 agent 经 rules 文件获得核心行为
- 记忆压缩带受保护片段（代码/路径/URL/表格等）与低收益质量回退
- 附基准产物与复现脚本（run_tool_filter_benchmarks.py 等）

## 适用场景

- Claude Code 长会话达到配额上限时降低 token 消耗
- MCP 重度工作流中防止 Burp/Playwright 大输出污染上下文
- 多 agent 团队在同一代码库保持上下文卫生
- 压缩臃肿的 CLAUDE.md 等规则文件

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L27: Governor started as a Claude Code plugin for context hygiene, tool-output
> L31: and context hygiene — works with any AI coding agent** via prompt-based skills.
> L71: |**Claude Code**|Plugin with hooks|Full: auto-filtering, telemetry, compression, drift guard, `/governor:*` command

## 星数曲线

```mermaid
xychart-beta
    title "0xhimanshu/governor 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-30", "2027-01-02"]
    y-axis "stars" 132 --> 135
    line [133, 134, 134]
```

2026-12-04 133 → 2027-01-02 134（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6f0aa2264874` · [字段定义](../../DATASET.md)*
