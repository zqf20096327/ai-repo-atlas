# naftiko/ikanos

⭐ 38 · Java · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/naftiko/ikanos) · [官网](https://ikanos.io) · 个人维护

**为 AI Agent 生成统一能力契约的规范驱动集成引擎**

Ikanos 是一个开源的规范驱动集成能力引擎：用户以单个 YAML 文件声明业务能力，引擎消费现有 HTTP API 与上游 MCP 服务器，将响应结构化为 JSON，并聚合成统一契约，同时以 REST 与 MCP 等多协议对外提供。支持 Bearer/API key/Basic/Digest 认证、多种数据格式转 JSON、Mustache/JSONPath 映射、沙箱脚本步骤、持久化执行与 OpenAPI 导入导出。安装提供 installer 脚本与 Docker 镜像两种途径。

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

- YAML 声明能力，无需编写 Java 代码，内嵌 Polychro 校验
- 同一能力同时以 MCP（工具/资源/提示/Agent Skills）与 REST 提供
- 消费 HTTP API 与上游 MCP 服务器作为数据来源
- 持久化执行：长时任务可跨重启恢复，并支持向调用方询问输入

## 适用场景

- 为 AI agent 提供受治理的 MCP 工具与上下文
- 在遗留或杂乱 API 之上封装统一治理契约
- 一份领域规范同时服务 REST 与 MCP 多类客户端
- 整合微服务/单体应用的多个端点为聚合流程

## 场景标签

`Agent 框架` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L8: **Ikanos** is the open source capability engine for Spec-Driven Integration.
> L14: - :robot: **You're building AI agents** — give agents governed MCP tools and Agent Skills without writing handlers,
> L25: |**Multi-Protocol Servers**|Serve one capability as **MCP** (tools, resources, prompts, agent Skills, MCP Apps), **

## 星数曲线

```mermaid
xychart-beta
    title "naftiko/ikanos 星数(近 4 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-12-07"]
    y-axis "stars" 37 --> 40
    line [38, 39, 38, 38]
```

2026-11-07 38 → 2026-12-07 38（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `72f6beb9b1a6` · [字段定义](../../DATASET.md)*
