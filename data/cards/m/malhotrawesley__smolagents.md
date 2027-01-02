# malhotrawesley/smolagents

⭐ 579 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/malhotrawesley/smolagents) · [官网](https://malhotrawesley.github.io/smolagents/) · 个人维护

**面向开发者的代码生成型 AI agent Python 库**

Smolagents 是一个用于构建会编写代码的 AI agent 的轻量级 Python 库，提供沙箱化代码执行、多步工具调用与可替换的 LLM 后端，支持 Windows 10/11。README 以访谈形式呈现一位数据分析师的使用方式：单文件内定义工具函数后交由 CodeAgent 决定执行步骤，通过终端步骤日志观察运行，最终在沙箱后端中执行并导出生成脚本。页面声明为独立撰写、非官方维护者出品，行为可能随库版本变化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持沙箱化代码执行，可切换执行后端
- 多步工具调用，工具以普通 Python 函数定义
- 模型无关的 LLM 后端，可自由更换模型
- 支持 Windows 10/11 平台

## 适用场景

- 让 agent 编写数据清洗与格式转换脚本并交付可运行代码
- 用少量工具函数快速搭建多步任务 agent
- 需要在沙箱中隔离执行 agent 生成代码的场景

## 场景标签

`Agent 框架` `数据分析` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Smolagents, Python agent library, sandboxed code execution, multi-step tool calling
> L59: Smolagents is an open source Python library maintained by its community of contributors. Windows is a supported pla

## 星数曲线

```mermaid
xychart-beta
    title "malhotrawesley/smolagents 星数(近 9 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 632
    line [45, 180, 257, 371, 434, 500, 568, 579, 579]
```

2026-12-24 45 → 2027-01-02 579（+534）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `78fbd3f0378f` · [字段定义](../../DATASET.md)*
