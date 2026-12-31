# fishmingyu/agent-infra-cookbook

⭐ 55 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/fishmingyu/agent-infra-cookbook) · [官网](https://fishmingyu.github.io/agent-infra-cookbook/) · 个人维护

**逐层构建 agent 运行时的交互式教学库与课程**

以纯 Python 标准库从零实现 agent 基础设施的教学项目：HTTP 模型调用、流式、工具调用、agent 循环、会话与压缩、沙箱、子 agent、MCP、持久化运行、评测与自我改进，共十一章、每章一层，附文档、可运行示例与测试。`agent` 包无运行时依赖、无 provider SDK；离线示例使用脚本化模型无需 API key，也可配 OpenRouter key 调用真实模型。配套交互式课程 The Agent Lab，分十一阶段并附检查点练习。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 标准库实现的 agent 运行时，无运行时依赖与 provider SDK
- 离线示例用脚本化模型，无需 API key 即可运行
- 覆盖 MCP、沙箱（bubblewrap/Seatbelt/Docker）、多 agent、持久化运行、评测等主题
- 分层架构由 test_layers.py 强制约束

## 适用场景

- 逐层学习 agent 运行时的实现原理
- 不依赖 SDK 阅读从提示词到模型的每一行代码
- 按课程路径搭建一个报告助手并完成各阶段检查点

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3:  Learn how agents work by building one: an agent runtime in Python's standard library, one layer at a time.
> L73: The Agent Lab is the course built on this code: interactive
> L23: Each chapter adds one layer, with a doc, runnable examples and tests. The `agent` package has no runtime dependenci

## 星数曲线

```mermaid
xychart-beta
    title "fishmingyu/agent-infra-cookbook 星数(近 13 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-23", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 17 --> 58
    line [20, 26, 37, 41, 44, 45, 46, 47, 50, 51, 52, 54, 55]
```

2026-12-02 20 → 2026-12-31 55（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a97a2c6c25fb` · [字段定义](../../DATASET.md)*
