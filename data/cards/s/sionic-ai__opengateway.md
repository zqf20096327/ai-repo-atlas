# sionic-ai/opengateway

⭐ 9 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/sionic-ai/opengateway) · [官网](https://opengateway.ai) · 组织维护

**为编码 agent 提供调用 OpenGateway 网关 API 的技能参考集**

为 OpenGateway（一个提供统一 API key 与 base URL 的模型网关）编写的 Agent Skills 集合：每个技能向编码 agent 提供请求格式、模型 ID 规则、端点与错误行为等参考。技能按会话上下文加载，覆盖数据面调用、从 OpenRouter 迁移、UltraFast/Eco 档位选择与并发重试、结构化决策问题四类。技能本身不含脚本、不发起网络调用，纯为 agent 参考材料；支持 Claude Code、Cursor 等多种 agent 的插件/CLI 安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 API 调用、迁移、档位选择、结构化决策四类技能
- 按会话上下文触发加载，无需脚本与网络调用
- 提供 plugin、git clone、gh skill、npx skills 多种安装路径
- 统一 base URL 与 API key，`GET /v1/models` 为权威目录

## 适用场景

- 让编码 agent 正确调用 OpenGateway 的模型 API
- 把现有 OpenRouter 集成迁移到 OpenGateway
- 按等待场景在 UltraFast 与 Eco 模型档位间选择
- 在代码中以类型化问题获取概率输出

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L25: A collection of Agent Skills for building with OpenGateway. Each skill gives a coding agent the request shapes, mod
> L190: The skills contain no scripts and make no network calls on their own; they are reference material for the agent.

## 星数曲线

```mermaid
xychart-beta
    title "sionic-ai/opengateway 星数(近 4 点)"
    x-axis ["2026-12-14", "2026-12-20", "2026-12-21", "2026-12-24"]
    y-axis "stars" 2 --> 10
    line [3, 7, 9, 9]
```

2026-12-14 3 → 2026-12-24 9（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `a56f62342304` · [字段定义](../../DATASET.md)*
