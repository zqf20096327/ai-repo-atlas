# langgenius/graphon

⭐ 92 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/langgenius/graphon) · 组织维护 · 中文 README

**面向 agentic AI 工作流的 Python 图执行引擎**

以 Python 库形式提供的图执行引擎，用于运行 agentic AI 工作流：基于队列的引擎编排与事件驱动执行，支持图的解析、校验与流式构建，运行时状态与变量由 Frame 持有并共享。内置常见工作流模式的节点实现，支持 DSL 导入（含 Slim 封装的 LLM 节点），提供 HTTP、文件、工具与人工输入的集成协议，引擎层可扩展并支持外部命令通道。README 未给出完整安装命令，需按开发环境搭建文档配置后运行示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于队列的 Engine 编排，事件驱动执行
- 图解析、校验与流式构建 API
- DSL 导入支持，附带 Slim 封装的 LLM 节点
- HTTP、文件、工具与人工输入集成协议

## 适用场景

- 构建和运行基于图结构的 agentic AI 工作流
- 以 DSL 定义工作流后导入引擎执行
- 扩展引擎层接入自定义节点与外部命令通道

## 场景标签

`工作流自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: Graphon is a Python graph execution engine for agentic AI workflows.
> L11: - DSL import support with Slim-backed LLM nodes

## 星数曲线

```mermaid
xychart-beta
    title "langgenius/graphon 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-11-27", "2026-12-09", "2026-12-12", "2026-12-20", "2026-12-22"]
    y-axis "stars" 89 --> 94
    line [90, 91, 92, 93, 92, 92]
```

2026-11-23 90 → 2026-12-22 92（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `c13118620f65` · [字段定义](../../DATASET.md)*
