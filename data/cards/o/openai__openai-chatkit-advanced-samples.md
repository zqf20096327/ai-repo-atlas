# openai/openai-chatkit-advanced-samples

⭐ 679 · TypeScript · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/openai/openai-chatkit-advanced-samples) · [官网](https://platform.openai.com/docs/guides/chatkit) · 组织维护

**用 ChatKit SDK 构建对话式应用的开发者示例集**

OpenAI 提供的 ChatKit 进阶示例集合，每个示例由 React+Vite 前端与 FastAPI 后端组成，后端使用 ChatKit Python SDK 与 OpenAI Agents SDK。共含 4 个示例（Cat Lounge、Customer Support、News Guide、Metro Map），演示会话中控制界面、客户端/服务器 action、附件与转录、agent 路由等模式；提供一条命令启动前后端、模型选择指南与本地 lint/测试脚本。示例使用虚构数据与未鉴权端点，后端数据存于内存，重启即重置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4 个前后端完整示例（React+Vite / FastAPI）
- 使用 ChatKit Python SDK 与 OpenAI Agents SDK
- 一条命令从 lockfile 安装并启动前后端
- 特性索引表覆盖 widget、命令、附件、转录、agent 路由等模式

## 适用场景

- 学习 ChatKit 与 Agents SDK 的浏览器到 agent 集成方式
- 参考示例实现会话中更新界面的交互组件
- 搭建客户支持或内容摘要类聊天应用原型

## 场景标签

`聊天机器人` `教程课程` · 领域:对话与助手

## 证据(README 行号)

> L3: Each sample pairs a React and Vite frontend with a FastAPI server. The server uses the ChatKit Python SDK and the Op
> L24: Follow the integration guide to trace a request from the browser to an agent and back. Each sample also has a walkt

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-chatkit-advanced-samples 星数(近 10 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-02", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-25"]
    y-axis "stars" 670 --> 680
    line [671, 672, 673, 674, 675, 676, 678, 679, 677, 679]
```

2026-11-26 671 → 2026-12-25 679（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `5715f24db9db` · [字段定义](../../DATASET.md)*
