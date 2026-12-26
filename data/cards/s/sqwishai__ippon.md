# sqwishai/ippon

⭐ 162 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/sqwishai/ippon) · [官网](https://sqwish.ai/blog/ippon) · 组织维护

**Mac 本地决策模型运行时：面向 agent 输出本地判定结果**

面向 Apple silicon Mac 的本地推理运行时，主打决策模型：对文本、图像、音频、视频回答是非题、选择题、评分题并给出概率，README 给出延迟数字与宣称无需 PyTorch 或云 API。以本地服务器形式运行，支持 Claude Code、Codex、Cursor 等 agent 接入，提供 MCP server、Python SDK（ippon.Decider）与 HTTP API，兼容 TypeSafe System One、Perplexity Decisions、OpenAI structured outputs、llama.cpp 模型列表等接口。仅支持 macOS 15+ 与 Apple silicon；模型下载须接受各模型创作者许可，微调需使用其在线 console。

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

- 本地决策模型服务器：是非/选择/评分问答并返回概率，默认缓存答案
- 多模态输入：文本、图像、音频、视频
- 接入 Claude Code/Codex/Cursor/OpenCode 等 agent，并提供 MCP server
- 兼容 System One、Perplexity Decisions、OpenAI structured outputs、llama.cpp 模型列表等 API

## 适用场景

- 让本地编码 agent（Claude Code 等）批量判定 issue 分类等任务
- 在本机对工单/客户消息跑是非题、选择题并拿到概率
- 为已有 System One / OpenAI SDK 代码把 base URL 指到本地服务器

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L35: Set up ippon on this Mac, the runtime for local decision models at
> L145: If your code already calls a System One API, point its base URL at `http://127.0.0.1:8000` and the same requests r
> L162: `ippon claude` opens Claude Code with your decision model ready for that session, and `ippon codex`,

## 星数曲线

```mermaid
xychart-beta
    title "sqwishai/ippon 星数(近 18 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 49 --> 172
    line [59, 60, 63, 64, 68, 71, 73, 119, 140, 148, 150, 152, 154, 158, 159, 161, 160, 162]
```

2026-11-28 59 → 2026-12-26 162（+103）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `70e2b307f5da` · [字段定义](../../DATASET.md)*
