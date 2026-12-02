# actonos/actonos

⭐ 53 · Go · Apache-2.0 · 推送 2026-11-01 · [GitHub](https://github.com/actonos/actonos) · [官网](https://actonos.github.io/docs/) · 组织维护

**给个人/开发者的 24/7 自治 AI agent 内核操作系统**

以单一静态二进制 actond 为核心的 appliance 操作系统，运行于裸机 MiniPC 或 Docker 容器，支持全天候运行。核心机制包括：可自定义 persona、系统提示、工具绑定与 LLM 模型的通用 agent 引擎；基于 Goroutine 的 agent 间委派与任务编排；Wazero WASM 沙箱插件（工具、消息通道、SaaS 连接器）；SQLite FTS5 + Chromem-go 的本地 RAG 混合记忆（嵌入由 multilingual-e5-small ONNX 本地生成）；热加载 MCP 服务器与插件；OAuth 2.1 认证、原子 OTA 更新与 Tailscale 内网穿透。邮件发送默认关闭，需规则或批准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通用 agent 引擎：自定义 persona、系统提示、工具绑定与委派范围
- Multi-Agent 编排：orchestration agent 分解任务并派发给子 agent
- Wazero WASM 沙箱插件 + 热加载 MCP 服务器，无需重启
- 本地 ONNX 嵌入的 SQLite FTS5 + Chromem-go 混合 RAG 记忆

## 适用场景

- 在一台 MiniPC 上长期运行自治 agent 服务
- 搭建多 agent 协作与任务委派的私有环境
- 通过 Tailscale 远程访问家中的 agent 服务

## 场景标签

`Agent 框架` `Agent 记忆` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Extensible AI Agent Operating System Kernel**
> L21: |**Universal Agent Engine**|Create unlimited AI agents with custom personas, system prompts, tool bindings, LLM mod
> L25: |**Dynamic Tooling Hub**|Hot-load MCP servers, WASM plugins, and Skill-as-a-Folder scripts at runtime — no restarts

## 星数曲线

```mermaid
xychart-beta
    title "actonos/actonos 星数(近 6 点)"
    x-axis ["2026-10-30", "2026-11-08", "2026-11-10", "2026-11-20", "2026-11-26", "2026-12-02"]
    y-axis "stars" 51 --> 79
    line [77, 57, 55, 54, 53, 53]
```

2026-10-30 77 → 2026-12-02 53（-24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `a4b4404ceced` · [字段定义](../../DATASET.md)*
