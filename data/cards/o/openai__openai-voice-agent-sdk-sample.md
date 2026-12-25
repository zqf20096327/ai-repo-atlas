# openai/openai-voice-agent-sdk-sample

⭐ 262 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/openai/openai-voice-agent-sdk-sample) · 组织维护

**为开发者演示如何基于 Agents SDK 构建语音 Agent 的示例应用**

OpenAI 官方示例仓库，展示如何用 Agents SDK 与 Python 构建语音 Agent。后端用 FastAPI 暴露 websocket 端点，前端用 Next.js 连接该 websocket 服务，支持多轮对话、按键说话音频模式、函数调用与流式响应/工具调用。定位为构建自定义会话助手的起点；README 明确说明示例无用户认证与消费限额，密钥需保留在服务端且服务仅限本地运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- FastAPI websocket 后端 + Next.js 前端的完整语音 Agent 示例
- 支持多轮对话、按键说话、函数调用与流式工具调用
- 提供 e2e 浏览器测试（模拟麦克风、替换上游模型调用、无需 API key）
- GitHub Actions 产出包含源码与生产构建的 14 天 artifact

## 适用场景

- 以此为起点定制开发自己的语音对话助手
- 学习 Agents SDK 的语音能力接入方式
- 参考 websocket 架构实现流式语音交互

## 场景标签

`语音 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L8: This repository contains a sample app to highlight how to build voice agents using the Agents SDK and Python. The ba
> L17: This app is meant to be used as a starting point to build a conversational assistant that you can customize to your

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-voice-agent-sdk-sample 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 261 --> 263
    line [262, 262]
```

2026-12-24 262 → 2026-12-25 262（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `fd5a090c3b26` · [字段定义](../../DATASET.md)*
