# sqwishai/ippon

⭐ 158 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/sqwishai/ippon) · [官网](https://sqwish.ai/blog/ippon) · 组织维护

**Mac 本地决策模型运行时：让 agent 快速读取文本/音视频判定**

面向 agent 工作负载的本地推理运行时：运行 Kettei 系列决策模型，对文本、图片、音频、视频输出概率化判定（yes/no、选项概率、评分），无需 PyTorch 或云端 API。提供 CLI（ippon decide/serve/status）、Python SDK（Decider）与 MCP server，可被 Claude Code、Codex、Cursor 等工具接入，服务端兼容多种决策 API。限制：仅支持 Apple silicon Mac 与 macOS 15+，模型下载需接受各创建者许可，近阈值判定需自行验证。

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

- 多模态输入（文本/图片/音频/视频），按模型自身代码的读取方式预处理
- 一台服务器可被多个 agent 共享，含答案缓存与实时吞吐监控（ippon status）
- 每个模型构建与其创建者代码逐概率比对，提供 ippon verify / ippon eval 验证工具
- 兼容 llama.cpp 模型列表端点及 TypeSafe/Perplexity/SGLang 决策 API

## 适用场景

- 让 Claude Code 等编码 agent 在本地对 issue/评论批量分类
- 客服流程中判定退款、计费、紧急度等结构化问题并给出概率
- 在本机私有数据上跑判定，数据不出 Mac
- 用自有标注样本微调或评测决策模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: ippon, run decision models on your mac
> L35: Set up ippon on this Mac, the runtime for local decision models at
> L131: To share one model with every app and agent on your Mac, serve it. In a terminal, `ippon serve kettei-core` prints

## 星数曲线

```mermaid
xychart-beta
    title "sqwishai/ippon 星数(近 14 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-21", "2026-12-22"]
    y-axis "stars" 50 --> 167
    line [59, 60, 63, 64, 68, 71, 73, 119, 140, 148, 150, 152, 154, 158]
```

2026-11-28 59 → 2026-12-22 158（+99）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `5f9e387b9f5d` · [字段定义](../../DATASET.md)*
