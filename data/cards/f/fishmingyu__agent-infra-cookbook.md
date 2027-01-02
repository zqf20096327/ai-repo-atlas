# fishmingyu/agent-infra-cookbook

⭐ 60 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/fishmingyu/agent-infra-cookbook) · [官网](https://fishmingyu.github.io/agent-infra-cookbook/) · 个人维护 · 中文 README

**用纯标准库逐层搭建 agent 运行时的互动教程课程**

通过动手构建学习 agent 基础设施的开源教材：按 13 个阶段、逐章添加 HTTP 模型调用、流式、工具调用、agent 循环、会话与压缩、沙箱、子代理、MCP、持久化运行、评测与自我改进等层次；agent 包无运行时依赖、无 provider SDK，全部代码可读可跑，离线示例无需 API key，接真实模型可配 OpenRouter key。附带 CLI 与交互式课程站点 The Agent Lab，核心课程有中文版。面向学习者与开发者。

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

- agent 包仅用 Python 标准库，无 provider SDK，逐层构建
- 13 阶段课程覆盖沙箱、MCP、持久化运行、评测与自我改进
- 离线示例无需 API key 即可运行并测试
- CLI 支持流式输出、会话保存与 bubblewrap/Seatbelt/Docker 沙箱

## 适用场景

- 想从零理解 agent 运行时内部机制的工程师
- 为 LLM 教学寻找无 API key 的离线课程材料
- 参考 MCP、沙箱与多代理协作的可运行实现

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5:  Learn how agents work by building one: an agent runtime in Python's standard library, one layer at a time.
> L23: The cookbook builds the infrastructure behind an agent: HTTP model calls, streaming, tools, the agent loop,
> L75: The Agent Lab is the course built on this code: interactive

## 星数曲线

```mermaid
xychart-beta
    title "fishmingyu/agent-infra-cookbook 星数(近 13 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-23", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 35 --> 60
    line [37, 41, 44, 45, 46, 47, 50, 51, 52, 54, 55, 58, 58]
```

2026-12-04 37 → 2027-01-02 58（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `5fddd6792247` · [字段定义](../../DATASET.md)*
