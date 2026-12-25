# openminion/openminion

⭐ 164 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/openminion/openminion) · 组织维护

**本机运行的工具型 AI agent 运行时，提供 CLI/API/HTTP 多种入口**

OpenMinion 是一个以 Python 实现的本地优先 agent 运行时，可在自有机器上运行可检查的 agent，统一覆盖 CLI、Python API、本地 HTTP API 与守护进程四种运行面，内置持久会话、结构化工具、记忆记录与策略门控执行。面向需要在本地运行有界工具调用工作流的开发者与运维者。当前为 0.1.x 公开预览阶段，不提供完全自主长时间任务或托管云服务；未配置沙箱时主机命令默认禁用。安装支持 pipx/uv/pip 与源码方式，需 Python 3.11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 统一运行面：CLI、Python API、本地 HTTP API、守护进程执行共享同一编排模型
- 结构化工具带模型侧契约与策略门控执行，@tool 装饰器区分只读与写入确认
- 本地持久状态：session、run、artifact、memory record、conversation
- 权限分级（Read only/Ask/Workspace auto/Full access）与授权持久化、可撤销

## 适用场景

- 在本机运行有界的工具调用 agent 工作流
- 用 Python SDK 将 agent 会话嵌入自有应用
- 通过守护进程或 HTTP API 让其他进程提交 agent 轮次
- 多个 agent 在同一 Focus 房间内协作并路由消息

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Python-first, local-first runtime for tool-using AI agents.
> L18: OpenMinion is the public preview of a runtime for running inspectable
> L256: - one orchestration model across CLI, Python, HTTP, and daemon-backed paths

## 星数曲线

```mermaid
xychart-beta
    title "openminion/openminion 星数(近 26 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 45 --> 179
    line [56, 60, 61, 67, 69, 70, 76, 83, 86, 89, 94, 98, 108, 116, 126, 133, 138, 145, 153, 163, 168, 167, 166, 165, 164, 164]
```

2026-11-26 56 → 2026-12-25 164（+108）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `b7ec5f98238a` · [字段定义](../../DATASET.md)*
