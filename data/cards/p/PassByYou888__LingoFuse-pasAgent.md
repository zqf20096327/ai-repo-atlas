# PassByYou888/LingoFuse-pasAgent

⭐ 14 · Pascal · MIT · 推送 2026-12-27 · [GitHub](https://github.com/PassByYou888/LingoFuse-pasAgent) · [官网](https://github.com/PassByYou888/Z-AgentHub) · 组织维护 · 中文 README

**Z-AgentHub 的 Pascal 官方客户端：让存量 Pascal 桌面工具接入 Agent 能力**

Pascal（Delphi/Free Pascal）v1 线的 Z-AgentHub 官方客户端与原生工具提供者仓库。通过 LingoFuse JSON 协议（默认端点 ipc:z_agenthub）连接 Z-AgentHub 服务端，后者负责模型调用、Agent 主循环、多模态、会话与任务编排；本仓库将现有 Pascal 代码中的例程暴露为原生工具，供 Agent 调用并写回结果。仓库含客户端库（TZAgentHubClient，覆盖 22 个 JSON API）、互通探针与工具提供者示例，已移除自建 Python LLM/Agent 服务体系。需 Lazarus/Free Pascal 编译，并依赖 LingoFuse 动态库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TZAgentHubClient 客户端覆盖 22 个 JSON API（发现、会话、任务与编排）
- 将存量 Pascal 例程暴露为原生 LingoFuse 工具，无需重写应用
- 与 C++/C#/TypeScript/Pascal v3 客户端共享 Z-AgentHub 会话
- 内置 zNetV2 Pascal 基础库源码，无需子模块

## 适用场景

- 工厂/诊所等场景的存量 Pascal 工具接串口设备与本地数据库的同时接入 Agent
- 让 Agent 向 Pascal 应用请求报表、窗体更新或数据库检查
- 多语言客户端（C++/C#/TS/Pascal）协同共享同一 Z-AgentHub 会话

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: **LingoFuse-pasAgent 是 Z-AgentHub 的 Pascal 官方客户端与工具提供者仓库（v1 线），已移除自建 Python LLM/Agent 服务体系。**
> L59: |Z-AgentHub|智能体主循环、模型 Provider、多模态、结构化输出、会话、任务编排、MCP、鉴权与审计|
> L129: - 不包含模型推理、Agent 主循环、Provider 网关、会话存储、任务编排或 MCP 服务端实现。

## 星数曲线

```mermaid
xychart-beta
    title "PassByYou888/LingoFuse-pasAgent 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-01 14 → 2026-12-31 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `c622fdfa09f5` · [字段定义](../../DATASET.md)*
