# fishmingyu/agent-infra-cookbook

⭐ 45 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/fishmingyu/agent-infra-cookbook) · [官网](https://fishmingyu.github.io/agent-infra-cookbook/) · 个人维护

**用标准库逐层构建 agent 运行时的教学课程，无需 API key**

以教程形式逐层拆解 agent 基础设施：HTTP 模型调用、流式输出、工具调用、agent 循环、会话与压缩、沙箱、子代理、MCP、持久化运行与自我改进，共十个阶段。每章附文档、可运行示例与测试；`agent` 包无运行时依赖、不使用 provider SDK。默认离线示例使用脚本化模型，无需 API key；接真实模型需配置 OpenRouter key。命令执行经 bubblewrap/Seatbelt/Docker 沙箱隔离。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Python 标准库实现，无运行时依赖与 provider SDK
- 离线脚本化模型示例，学习路径无需 API key
- 十个阶段覆盖从单次请求到自我改进 agent
- bubblewrap/Seatbelt/Docker 沙箱与工具审批机制

## 适用场景

- 逐层学习 agent 运行时的内部实现机制
- 参考其沙箱、MCP 客户端与多代理协调的设计
- 用可复现的离线示例教学 agent 基础设施

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3:  Learn how agents work by building one: an agent runtime in Python's standard library, one layer at a time.
> L21: The cookbook builds the infrastructure behind an agent: HTTP model calls, streaming, tools, the agent loop,
> L72: The Agent Lab is the course built on this code: interactive

## 星数曲线

```mermaid
xychart-beta
    title "fishmingyu/agent-infra-cookbook 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 18 --> 47
    line [20, 26, 37, 41, 44, 45]
```

2026-12-02 20 → 2026-12-07 45（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `74b3326e0ed6` · [字段定义](../../DATASET.md)*
