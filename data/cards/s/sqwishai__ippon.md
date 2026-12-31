# sqwishai/ippon

⭐ 165 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/sqwishai/ippon) · [官网](https://sqwish.ai/blog/ippon) · 组织维护

**Mac 本地决策模型运行时：毫秒级判断文本/图像/音视频**

面向 Apple silicon Mac 的本地推理运行时，运行决策模型：对文本、图像、音频、视频输出是/否概率、选项概率或评分，而非自由生成。设计为 Agent 后端：CLI（ippon decide）、Python SDK（Decider）、HTTP 服务（ippon serve），兼容 OpenAI 结构化输出、TypeSafe System One、Perplexity Decisions、SGLang 等 API 格式，并提供 MCP server 与 Claude Code、Codex、Cursor 等工具的启动命令。数据不出本机，无 PyTorch 与云 API。限制：仅支持 macOS 15+ 的 Apple silicon Mac；模型下载需接受创作者许可。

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

- 决策模型本地推理：是/否概率、选项概率、评分三类答案
- HTTP 服务兼容 OpenAI 结构化输出与多个决策 API 格式
- MCP server 与 Claude Code/Codex/Cursor 等 Agent 工具集成
- 多模态输入含图像、音频、视频与 PDF

## 适用场景

- 为本地 Agent 提供低延迟的判断类推理后端
- 对工单、评论等文本做分类与判定
- 本机私有处理图像、音频、视频的判断任务

## 场景标签

`推理引擎` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L1: ippon, run decision models on your mac
> L136: To share one model with every app and agent on your Mac, serve it. In a terminal, `ippon serve kettei-core` prints
> L173: To keep it in every session, add ippon's MCP server.

## 星数曲线

```mermaid
xychart-beta
    title "sqwishai/ippon 星数(近 18 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 54 --> 175
    line [64, 68, 71, 73, 119, 140, 148, 150, 152, 154, 158, 159, 161, 160, 162, 163, 165, 165]
```

2026-12-02 64 → 2026-12-31 165（+101）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `32e7e5e457ea` · [字段定义](../../DATASET.md)*
