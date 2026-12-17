# sqwishai/ippon

⭐ 152 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/sqwishai/ippon) · [官网](https://sqwish.ai/blog/ippon) · 组织维护

**Mac 本地决策模型运行时：让 agent 低延迟获取概率判定**

面向 Apple silicon Mac 的本地推理运行时，运行『决策模型』并对文本、图像、音频、视频输出 yes/no 概率、选项分布与分数。提供 CLI（ippon decide）、Python 库（ippon.Decider）、本地 HTTP 服务器（ippon serve）与 MCP 服务器，可在 Claude Code、Codex、Cursor 等 agent 中调用；兼容 TypeSafe System One、Perplexity Decisions 与 SGLang 的 API 格式，并可复用 llama.cpp 模型列表接口。每个模型构建与创作者自身代码的输出概率做容差校验（ippon verify/eval）。模型许可由下载时确认。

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

- 多模态读取：文本/图像/音频/视频按模型自身代码的预处理方式输入
- 多进程共享一个本地服务器（ippon serve/start），带吞吐与缓存监控（ippon status）
- 内置答案缓存，重复请求返回首次结果，可用 --answer-cache 0 关闭
- ippon verify/eval 对模型构建做创作者容差校验与阈值评估

## 适用场景

- 让 coding agent（Claude Code/Cursor 等）对 issue、评论批量做分类判定
- 本地对客服消息判定退款意向、紧急度并拿到概率
- 通过兼容 API 让已有 System One/SGLang 客户端改走本机推理

## 场景标签

`推理引擎` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L47: - Made for agents, with many questions in one read, growing conversations and one model shared by all your agents.
> L130: To share one model with every app and agent on your Mac, serve it. In a terminal, `ippon serve kettei-core` prints
> L204: From another process, language, or the Sqwish Labs SDK, `ippon serve` answers the

## 星数曲线

```mermaid
xychart-beta
    title "sqwishai/ippon 星数(近 13 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17"]
    y-axis "stars" 50 --> 161
    line [59, 60, 63, 64, 68, 71, 73, 119, 140, 148, 150, 152, 152]
```

2026-11-28 59 → 2026-12-17 152（+93）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `46e2eae1ade6` · [字段定义](../../DATASET.md)*
