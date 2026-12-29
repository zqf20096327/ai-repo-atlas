# kiyeonjeon21/vibeframe

⭐ 187 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/kiyeonjeon21/vibeframe) · [官网](https://vibeframe.ai) · 个人维护

**面向人和 agent 的媒体生成执行层：预算内可控成本**

在自有 provider key 上统一处理媒体模型调用周边事务：请求前估算价格并强制成本上限、以 take 记录每次调用的提示词/文件哈希/provider 任务/费用来源、对返回文件做检查并在失败时以 JSON 给出后续动作。终端走 CLI，编码 agent 走 MCP，应用走 HTTP API 与 TypeScript SDK，自动化走 YAML workflow。视频是首个经过真实 provider 验证的工作负载，通用执行层仅在 mock provider 上验证过，标注为 Experimental。MIT 许可。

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

- 请求前无 key 估算价格，发送前强制执行 --max-cost 上限
- take 记录每次付费调用的 prompt、文件哈希、provider 任务与费用
- draft/final 双档位分层生成，廉价档先出草稿
- MCP 服务器可配置到 Claude Code、Codex、Cursor 与 Claude Desktop

## 适用场景

- 让 coding agent 在预算上限内生成宣传视频
- 为媒体生成流水线补齐鉴权、重试、成本控制等基建
- 逐 shot 记录费用并回滚更好的 take
- 无 key 时以本地旁白与 HTML 场景零成本跑通流程

## 场景标签

`语音合成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L7: Every application and agent that generates media rebuilds the same things around the provider call: authentication, 
> L8: VibeFrame does that once, on your own provider keys:
> L14: People reach it from a terminal, coding agents (Claude Code, Codex, Cursor) through the CLI or MCP, applications th

## 星数曲线

```mermaid
xychart-beta
    title "kiyeonjeon21/vibeframe 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-29"]
    y-axis "stars" 186 --> 188
    line [187, 187]
```

2026-12-27 187 → 2026-12-29 187（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `9421db7f157c` · [字段定义](../../DATASET.md)*
