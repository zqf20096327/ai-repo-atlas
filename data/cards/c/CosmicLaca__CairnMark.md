# CosmicLaca/CairnMark

⭐ 5 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/CosmicLaca/CairnMark) · 个人维护

**本地优先的浏览器端 LLM 聊天工作台，含基准测试创建**

一个绑定在 localhost 的单用户聊天工作区，把本地（llama.cpp、vLLM）与托管 API 模型接入同一浏览器界面，聊天数据保留在本机。功能包括多标签并行对话、上下文压缩与计量、MCP 工具调用（llama.cpp 管理与自管理服务器）、附件处理（MinerU 文档处理、音视频预览）、聊天内关键词/语义搜索，以及从主题和自定义提示生成基准 JSON 并对启用模型批量执行的基准流程。需要 Python 3.14 与 FFmpeg；预览版未实现评测、结果导出与多用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 多标签聊天与回复标签：同一提示可用另一模型或设置重新生成
- MCP 工具支持：per-request 工具范围、本地端点自动启停、回复显示所用工具
- 从主题与自定义提示生成基准 JSON 并批量对模型执行（开发中）
- 托管 API key 静态加密存储，仅绑定 127.0.0.1

## 适用场景

- 在本地浏览器界面统一管理本地与托管模型对话
- 为小上下文模型手动控制历史与压缩上下文
- 为主题生成提示集并对多个模型批量跑基准请求

## 场景标签

`聊天机器人` `模型评测` · 领域:对话与助手

## 证据(README 行号)

> L12: A private, localhost chat workspace for local and hosted AI models, with MCP tool support.
> L36: Connect llama.cpp, vLLM, major hosted APIs, or a custom OpenAI-compatible endpoint. Discover model catalogs, switch
> L63: ### Benchmark creation and checking (work in progress)

## 星数曲线

```mermaid
xychart-beta
    title "CosmicLaca/CairnMark 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-17", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 6
    line [3, 4, 3, 4, 5, 5]
```

2026-12-04 3 → 2027-01-01 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `b04ae7a29179` · [字段定义](../../DATASET.md)*
