# fishmingyu/agent-infra-cookbook

⭐ 50 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/fishmingyu/agent-infra-cookbook) · [官网](https://fishmingyu.github.io/agent-infra-cookbook/) · 个人维护

**用 Python 标准库逐层搭建 agent 运行时的交互式教程**

一个教程型项目：以分章节方式在 Python 标准库上从零构建 agent 基础设施，内容覆盖 HTTP 模型调用、流式输出、工具调用、agent 循环、会话与压缩、沙箱、子代理、MCP、持久化运行、评测与自我改进等 11 个阶段，每章附文档、可运行示例和测试。配套交互式课程 The Agent Lab（可播放图示+检查点练习）。离线示例使用脚本化模型，无需 API key；接入真实模型需 OpenRouter key。`agent` 包无运行时依赖、不带 provider SDK。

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

- 11 阶段课程：从单次模型请求到自我改进的 agent
- 离线脚本化模型示例，全程无需 API key
- agent 包无运行时依赖、无 provider SDK，代码可逐行阅读
- CLI 支持沙箱执行（bubblewrap/Seatbelt/Docker）与 MCP 工具加载

## 适用场景

- 系统学习 agent 运行时的内部机制
- 按章节动手实现工具调用、会话压缩、沙箱等组件
- 作为编码 agent 与多代理编排的教学参考

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3:  Learn how agents work by building one: an agent runtime in Python's standard library, one layer at a time.
> L21: The cookbook builds the infrastructure behind an agent: HTTP model calls, streaming, tools, the agent loop,
> L73: The Agent Lab is the course built on this code: interactive

## 星数曲线

```mermaid
xychart-beta
    title "fishmingyu/agent-infra-cookbook 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18"]
    y-axis "stars" 17 --> 53
    line [20, 26, 37, 41, 44, 45, 46, 47, 50, 50]
```

2026-12-02 20 → 2026-12-18 50（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `d98c5dcd11a2` · [字段定义](../../DATASET.md)*
