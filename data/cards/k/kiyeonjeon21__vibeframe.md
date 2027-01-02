# kiyeonjeon21/vibeframe

⭐ 188 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/kiyeonjeon21/vibeframe) · [官网](https://vibeframe.ai) · 个人维护

**面向个人与 agent 的媒体生成执行层：自带 key、先报价、硬性费用上限**

统一封装媒体生成模型调用周边的重复工作：认证、异步任务、轮询、重试、费用上限、下载、转换与结果校验，调用者自带各 provider 的 API key。每次付费运行可先无 key 估价，并在请求发出前强制费用上限（--max-cost）。以 take 记录保存提示词、文件哈希、provider 任务与费用来源。入口包括 CLI、MCP server（供 Claude Code/Codex/Cursor）、HTTP API 与 TypeScript SDK、YAML workflow。当前仅视频工作负载经真实 provider 验证；通用执行层仅在 mock provider 上测试。需 Node.js 20+、FFmpeg、Chrome/Chromium。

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

- 付费前估价与硬性 --max-cost 上限，无 key 也可 dry-run
- take 记录：prompt、文件哈希、provider 任务、费用及来源
- CLI / MCP / HTTP API / SDK / YAML workflow 共用一套执行器
- 结果校验（vibe inspect）与确定性修复（vibe scene repair）

## 适用场景

- 给 coding agent 一个可控制预算的视频生成工具
- 多人/多 agent 复用同一套 provider key 与费用记录
- 先用低价 tier 出草稿片段，再对保留镜头用 final tier

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L7: Every application and agent that generates media rebuilds the same things around the provider call: authentication, 
> L14: People reach it from a terminal, coding agents (Claude Code, Codex, Cursor) through the CLI or MCP, applications th
> L16: What runs today: **video is the first workload**, used with live providers (Seedance, Grok, Runway, Kling, Gemini O

## 星数曲线

```mermaid
xychart-beta
    title "kiyeonjeon21/vibeframe 星数(近 3 点)"
    x-axis ["2026-12-27", "2027-01-01", "2027-01-02"]
    y-axis "stars" 186 --> 189
    line [187, 188, 188]
```

2026-12-27 187 → 2027-01-02 188（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `d6eabe3b9d5e` · [字段定义](../../DATASET.md)*
