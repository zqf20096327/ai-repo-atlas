# sqwishai/ippon

⭐ 163 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/sqwishai/ippon) · [官网](https://sqwish.ai/blog/ippon) · 组织维护

**Mac 上本地运行决策模型的推理运行时，供 agent 调用**

面向 Apple silicon Mac 的本地决策模型运行时：以二进制安装器、pip 包或源码方式提供，用 `ippon decide` 在终端或 Python 进程内对文本、图片、音频、视频提出 yes/no、选项、评分类问题并返回概率；`ippon serve` 在本地开放 HTTP API，供 Claude Code、Codex、Cursor 等 agent 与 MCP 接入共享同一模型。带答案缓存与实时吞吐监控。需 macOS 15+ 与 Python 3.11+，运行模型前须接受模型创作者的许可。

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

- 多模态输入：文本、图像、音频、视频按模型自身代码的方式读取
- 本地 HTTP 服务（/v1/decide 等），兼容 OpenAI structured outputs、TypeSafe System One、Perplexity Decisions、SGLang、llama.cpp 模型列表等 API 形态
- 一个模型可被多个 agent 共享，支持答案缓存与逐客户端监控
- README 给出与 Ollama、oMLX、llama.cpp 及模型官方代码在同模型同请求下的耗时与内存对比数据

## 适用场景

- 让 coding agent 在本地对工单、评论做分类与判定，数据不出本机
- 客服文本自动判断是否退款、分派团队、紧急程度
- 对图片、音频、视频文件直接提问并获取概率化答案
- 为多个 agent 应用共享一个本地模型服务

## 场景标签

`推理引擎` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L1: ippon, run decision models on your mac
> L47: - Made for agents, with many questions in one read, growing conversations and one model shared by all your agents.
> L136: To share one model with every app and agent on your Mac, serve it. In a terminal, `ippon serve kettei-core` prints

## 星数曲线

```mermaid
xychart-beta
    title "sqwishai/ippon 星数(近 19 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 50 --> 173
    line [60, 63, 64, 68, 71, 73, 119, 140, 148, 150, 152, 154, 158, 159, 161, 160, 162, 163, 163]
```

2026-11-29 60 → 2026-12-28 163（+103）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `31ab2c59d1e3` · [字段定义](../../DATASET.md)*
