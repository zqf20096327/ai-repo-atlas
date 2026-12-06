# fishmingyu/agent-infra-cookbook

⭐ 44 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/fishmingyu/agent-infra-cookbook) · [官网](https://fishmingyu.github.io/agent-infra-cookbook/) · 个人维护

**用纯标准库逐层构建 agent 运行时的交互式教程课程**

一个教学项目：通过逐章添加一层的方式，用 Python 标准库从零构建 agent 基础设施——HTTP 模型调用、流式、工具、agent 循环、会话与压缩、沙箱、子 agent、MCP、持久化运行与自我改进，共十个阶段。每章配文档、可运行示例和测试；附带的 agent 包无运行时依赖、不使用 provider SDK。配套 The Agent Lab 交互课程，离线示例使用脚本化模型，无需 API key；接真实模型时通过 OpenRouter。面向想理解 agent 内部机制的学习者。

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

- agent 包零运行时依赖、无 provider SDK，可直接阅读每行实现
- 离线脚本化模型运行示例，无需 API key
- bubblewrap/Seatbelt/Docker 三种沙箱隔离 shell 命令
- 覆盖 MCP 客户端、多 agent 协作、持久化执行与评测基准

## 适用场景

- 逐层学习 agent 运行时的内部实现机制
- 在无 API key 的离线环境下跑通 agent 循环示例
- 按课程阶段练习工具调用、会话压缩与沙箱安全

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3:  Learn how agents work by building one: an agent runtime in Python's standard library, one layer at a time.
> L72: The Agent Lab is the course built on this code: interactive
> L76: to one report assistant. The lessons need no API key.

## 星数曲线

```mermaid
xychart-beta
    title "fishmingyu/agent-infra-cookbook 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 18 --> 46
    line [20, 26, 37, 41, 44]
```

2026-12-02 20 → 2026-12-06 44（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `928a5c74b9eb` · [字段定义](../../DATASET.md)*
