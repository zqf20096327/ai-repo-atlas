# openai/openai-chatkit-advanced-samples

⭐ 681 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/openai/openai-chatkit-advanced-samples) · [官网](https://platform.openai.com/docs/guides/chatkit) · 组织维护

**开发者用 ChatKit SDK 构建对话式应用的高级示例集**

OpenAI 官方的 ChatKit 高级示例仓库，含 Cat Lounge、Customer Support、News Guide、Metro Map 四个示例，每个为 React+Vite 前端配 FastAPI 后端，使用 ChatKit Python SDK 与 OpenAI Agents SDK。演示会话驱动的界面变化：组件卡片、客户端/服务端动作、斜杠命令、附件上传、语音转写、agent 路由等。需 Node.js 22/24、Python 3.11+、uv，设置 OPENAI_API_KEY 后一条命令启动前后端；数据存内存，会话一小时无操作过期，端点未认证仅限本地运行。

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
- 覆盖组件卡片、命令、确认卡、附件、转写、agent 路由等集成模式
- 按任务给出 GPT 模型选型表与降本切换方式
- 提供 lint/typecheck/浏览器集成测试等本地检查脚本

## 适用场景

- 学习如何把 ChatKit 聊天组件嵌入自己的前端应用
- 参考示例实现对话中动态更新的界面组件与工具面板
- 为客服、内容摘要、路线规划等场景搭建 agent 原型

## 场景标签

`聊天机器人` `教程课程` · 领域:对话与助手

## 证据(README 行号)

> L3: Each sample pairs a React and Vite frontend with a FastAPI server. The server uses the ChatKit Python SDK and the Op
> L8: 2. Set `OPENAI_API_KEY` in the shell that starts the backend. Keep it out of browser code and `VITE_` variables. The

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-chatkit-advanced-samples 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-25", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 672 --> 682
    line [673, 674, 675, 676, 678, 679, 677, 679, 680, 681, 681]
```

2026-12-02 673 → 2027-01-01 681（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `66eaa72472da` · [字段定义](../../DATASET.md)*
