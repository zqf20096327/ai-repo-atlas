# tengolabs/killbottleneck

⭐ 16 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/tengolabs/killbottleneck) · [官网](https://killbottleneck.com) · 组织维护

**可自托管的目标与流程地图工具，内置 AI 助手与 MCP 服务器**

自托管的目标图/流程图/思维导图工具：提供目标地图编辑器（节点、状态、评论、共享、导出）、团队日历、流程步骤循环节奏、时间跟踪、My day 面板与手机简化视图。可选 AI 助手在侧栏规划日程、整理笔记、起草项目、生成文档与图片，每个改动以卡片确认；通过 KB_AI_PROVIDER 配置任意 OpenAI 兼容端点或本地 Ollama 模型。内置 REST API 与 MCP 服务器（39 个工具），默认安装无遥测、无外部请求。MIT 许可，Docker Compose 一条命令部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 MCP 服务器（39 个工具）与 REST API，支持 Claude Desktop/Claude Code 对话式建图
- AI 端点可配置：OpenAI 兼容 API 或本地 Ollama，默认 KB_AI_PROVIDER=none
- 默认安装零遥测、不加载第三方 CDN，数据不出自建服务器
- 非 AI 功能完整：地图编辑、团队日历、时间跟踪、JSON 导出导入

## 适用场景

- 团队自托管项目管理与流程图，数据保留在公司服务器内
- 用本地大模型驱动日程规划与笔记整理助手
- 通过 MCP 让 AI 助手对话式创建和批量编辑目标地图
- 用 API 密钥让自建 agent 读写项目与任务

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L18: A visual picture of your projects, your company and its processes — goal maps that people and AI agents work on tog
> L119: AI is switched on in `.env` via `KB_AI_PROVIDER`:

## 星数曲线

```mermaid
xychart-beta
    title "tengolabs/killbottleneck 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-14", "2027-01-01"]
    y-axis "stars" 13 --> 17
    line [14, 15, 16, 16]
```

2026-12-03 14 → 2027-01-01 16（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `cb57db289e09` · [字段定义](../../DATASET.md)*
