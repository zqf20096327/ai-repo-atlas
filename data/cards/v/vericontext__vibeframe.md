# vericontext/vibeframe

⭐ 186 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/vericontext/vibeframe) · [官网](https://vibeframe.ai) · 个人维护

**供人与编码 agent 调用的视频生成执行层，自带成本上限**

面向终端用户与编码 agent 的媒体生成执行层：当前可用的工作负载是视频生成，用户通过 CLI、MCP 服务器（Claude Code/Codex/Cursor 配置输出）调用 Seedance、Grok、Runway、Kling、Gemini Omni 等自有 API key 的提供商。关键机制包括发送前强制执行的成本上限与无 key 估价（dry-run）、以 take 为单位的运行记录（prompt、文件哈希、任务与成本），以及对返回文件的结果检查与 JSON 形式的后续步骤提示。实验性的通用执行层仅在 mock 提供商上验证。需 Node.js 20+、FFmpeg、Chrome/Chromium。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 付费请求前强制成本上限，无 key 也可估价（dry-run 退出码 1 供 agent 循环停止）
- take 记录：prompt、按哈希的文件、提供商任务与成本来源
- draft/final 双成本分档与 take sheet 选片流程
- 通过 CLI、MCP、HTTP API/SDK、YAML workflow 多种入口共用同一执行器

## 适用场景

- 让编码 agent 在预算上限内生成短视频并保留每笔花费记录
- 先用低价档批量出草稿，再对保留镜头用高价档重生成
- 无 key 环境下用本地配音与 HTML 场景零成本跑通流水线

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L7: Every application and agent that generates media rebuilds the same things around the provider call: authentication, 
> L14: People reach it from a terminal, coding agents (Claude Code, Codex, Cursor) through the CLI or MCP, applications th
> L16: What runs today: **video is the first workload**, used with live providers (Seedance, Grok, Runway, Kling, Gemini O

## 星数曲线

```mermaid
xychart-beta
    title "vericontext/vibeframe 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-11-23", "2026-11-29", "2026-11-30", "2026-12-05", "2026-12-16", "2026-12-18"]
    y-axis "stars" 184 --> 187
    line [185, 186, 185, 186, 185, 186, 186]
```

2026-11-19 185 → 2026-12-18 186（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `0e74fa63e4ac` · [字段定义](../../DATASET.md)*
