# himanishankar/Research-agent

⭐ 4 · Python · 推送 2026-12-04 · [GitHub](https://github.com/himanishankar/Research-agent) · 个人维护

**基于 Flask+Streamlit+Gemini 的深度研究问答助手**

以 Google Gemini 为后端的研究助手应用，提供四类能力：生成结构化研究报告、长文摘要、主题/偏见等批判性分析，以及带上下文记忆的多轮对话，并保存历史研究记录供回看与再下载。架构为 Flask REST API（/research、/summarize、/analyze、/chat 四个端点）加 Streamlit 前端，分别运行在 5000 与 8501 端口，也可直接用 curl 调 API。需自备 GEMINI_API_KEY，通过 pip 安装依赖后以 start.bat 或手动双进程启动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四类 AI 能力：深度研究、摘要、批判性分析、上下文多轮对话
- Flask REST API 与 Streamlit UI 分离，API 可独立调用
- 历史研究记录可浏览与再下载
- 研究深度可通过请求参数（depth）控制

## 适用场景

- 对任意主题生成结构化研究报告
- 压缩长文本为摘要
- 以对话方式追问并保留上下文地研究一个问题

## 场景标签

`科研工具` `文档问答` `AI 写作` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: > AI-powered research assistant built with **Flask**, **Streamlit**, and **Google Gemini**.
> L9: |🔬 **Deep Research**|Get comprehensive, structured research reports on any topic|
> L87: - **AI**: Google Generative AI (Gemini)

## 星数曲线

```mermaid
xychart-beta
    title "himanishankar/Research-agent 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-12"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-06 3 → 2026-12-12 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `060cdc4c76ff` · [字段定义](../../DATASET.md)*
