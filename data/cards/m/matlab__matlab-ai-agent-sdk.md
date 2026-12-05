# matlab/matlab-ai-agent-sdk

⭐ 64 · MATLAB · NOASSERTION · 推送 2026-11-30 · [GitHub](https://github.com/matlab/matlab-ai-agent-sdk) · [官网](https://www.mathworks.com/matlabcentral/discussions/ai/) · 组织维护

**在 MATLAB 中构建并运行 AI agent 的 SDK**

MATLAB AI Agent SDK 提供在 MATLAB 环境中创建与运行 AI agent 的函数库：通过 aisdk.LLMClient 连接 OpenAI Chat Completions API、OpenAI Responses API、Ollama 及 OpenAI 兼容 API；用 aisdk.AIAgent 创建带系统提示与消息历史管理的 agent；可将 MATLAB 函数封装为 LLM 工具（aisdk.LLMTool），支持 agent workspace 传递大型数值数据以减少 token 消耗，并支持 MCP 服务器工具。当前为 Research Preview，API 可能变更，不接受外部 PR。要求 MATLAB R2023a 及以上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持 OpenAI、OpenAI Responses、Ollama 及 OpenAI 兼容 API 四类后端
- MATLAB 函数可封装为 LLM 工具，工具可在 agent workspace 中处理大型数值数据
- 支持接入 MCP 服务器提供的工具（MCPTool/aisdk.MCPClient）
- 通过 MATLAB Online 或 Add-On Explorer 安装

## 适用场景

- 在 MATLAB 中创建与 LLM 的多轮对话并保留消息历史
- 将 MATLAB 计算函数作为工具供 AI agent 调用
- 用多个子 agent 编排求解数学或数据拟合任务
- 从自然语言文本数据集中抽取并整理结构化表格

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: MATLAB® AI Agent SDK lets you build and run AI agents in MATLAB.
> L7: - Create agents based on OpenAI® Chat Completions API, OpenAI Responses API, Ollama™, or OpenAI-compatible APIs.
> L223: |aisdk.LLMClient|Connect to third-party LLM API|

## 星数曲线

```mermaid
xychart-beta
    title "matlab/matlab-ai-agent-sdk 星数(近 9 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-19", "2026-11-21", "2026-11-22", "2026-12-03", "2026-12-05"]
    y-axis "stars" 56 --> 65
    line [57, 60, 61, 60, 61, 62, 63, 64, 64]
```

2026-11-02 57 → 2026-12-05 64（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `1c7c5c772809` · [字段定义](../../DATASET.md)*
