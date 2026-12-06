# sqwishai/ippon

⭐ 71 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/sqwishai/ippon) · [官网](https://sqwish.ai/blog/ippon) · 组织维护

**在 Apple silicon Mac 上本地运行决策模型并输出概率的推理运行时**

ippon 是面向 macOS（Apple silicon）的决策模型本地运行时：加载支持文本、图像、音频、视频输入的模型，对请求输出 yes/no 概率、选项概率或分值，不生成文本、不依赖 PyTorch 或云 API。提供 CLI（decide/serve/status/verify/eval）、Python 库（Decider）与 HTTP 服务（/v1/decide、/v1/systemone、/v1/decisions），可接入 Claude Code、Codex、Cursor 等编码 agent，并通过 MCP 服务器共享模型。每个模型构建与创作者参考代码按公开容差校验；自带模型 Kettei Core/Dot 需确认其社区模型许可，运行时本身为 Apache-2.0。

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

- CLI、Python Decider 与 HTTP 服务三种调用方式，支持一次读取多个问题
- 答案缓存：Kettei Dot 重复请求默认 0.5 ms 返回，可 --answer-cache 0 关闭
- 每个模型构建与创作者代码按公开容差比对，提供 verify 与 eval 阈值工具
- MCP 服务器与 ippon claude/codex/cursor 等命令接入编码 agent

## 适用场景

- 在 Mac 本地对客户消息做退款/分类/评分等概率判定
- 让编码 agent（Claude Code、Cursor 等）通过 MCP 调用本地决策模型
- 多个 agent 共享同一本地模型服务并按客户端监控流量
- 用自有标注数据评估模型并选取判定阈值

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: ippon, run decision models on your mac
> L28: - Made for agents, with many questions in one read, growing conversations and one model shared by all your agents.
> L124: To share one model with every app and agent on your Mac, serve it. In a terminal, `ippon serve kettei-core` prints

## 星数曲线

```mermaid
xychart-beta
    title "sqwishai/ippon 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06"]
    y-axis "stars" 58 --> 72
    line [59, 60, 63, 64, 68, 71, 71]
```

2026-11-28 59 → 2026-12-06 71（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `01a2e4b6a052` · [字段定义](../../DATASET.md)*
