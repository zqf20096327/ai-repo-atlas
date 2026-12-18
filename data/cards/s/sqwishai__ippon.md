# sqwishai/ippon

⭐ 152 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/sqwishai/ippon) · [官网](https://sqwish.ai/blog/ippon) · 组织维护

**Mac 本地决策模型推理运行时，供 agent 调用**

面向 Apple silicon Mac 的本地推理运行时，运行「决策模型」：对文本、图像、音频、视频输入输出是/否概率、选项概率或分数，支持多问题一次读取、对话缓存复用与答案缓存。提供 CLI（decide/serve/status/verify/eval）、Python SDK 与 HTTP API，并以 MCP 服务器接入 Claude Code、Codex、Cursor 等 agent 工具。安装脚本卸载流程完整；模型下载前展示创建者许可；每个构建与模型创建者代码的概率做容差校验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地多模态决策：文本/图像/音频/视频输入输出概率判定
- 以 MCP 服务器与 ippon claude/codex/opencode 等命令接入多个 agent 工具
- HTTP 服务兼容 System One、Perplexity Decisions、SGLang 决策 API 及 llama.cpp 模型列表
- ippon verify/eval 按创建者容差校验构建并在自有标注样本上选阈值

## 适用场景

- 让 Claude Code 等 agent 对工单/评论做本地批量分类判定
- 在自有标注数据上微调并校准决策模型的判定阈值
- 以本地 HTTP API 替换云端决策 API 的调用地址

## 场景标签

`推理引擎` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L1: ippon, run decision models on your mac
> L35: Set up ippon on this Mac, the runtime for local decision models at
> L131: To share one model with every app and agent on your Mac, serve it. In a terminal, `ippon serve kettei-core` prints

## 星数曲线

```mermaid
xychart-beta
    title "sqwishai/ippon 星数(近 13 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18"]
    y-axis "stars" 50 --> 161
    line [59, 60, 63, 64, 68, 71, 73, 119, 140, 148, 150, 152, 152]
```

2026-11-28 59 → 2026-12-18 152（+93）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `93b430762cee` · [字段定义](../../DATASET.md)*
