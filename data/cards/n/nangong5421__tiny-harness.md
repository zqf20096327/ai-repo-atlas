# nangong5421/tiny-harness

⭐ 4 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/nangong5421/tiny-harness) · [官网](https://pypi.org/project/tiny-agent-harness/) · 个人维护 · 中文 README

**轻量 Python agent 框架：把函数注册为工具供 LLM 调用**

面向初学者和想理解 agent 循环的开发者的轻量 Python agent harness：将 Python 函数注册为工具，调用 OpenAI 兼容模型执行函数调用并返回结果直至得出最终答案。核心循环在 core.py（不足 300 行）。工具通过 @safe/@danger 标记区分自动执行与需审批的调用，支持插件钩子（before_model/after_tool 等）记录审计日志，支持 --resume 恢复会话与 --pack 打包为单文件运行。示例使用本地 Ollama 模型，无需 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 Python 函数注册为 LLM 工具，核心循环不足 300 行
- @safe/@danger 标记与审批插件实现风险调用人工确认
- before_model/after_tool 等插件钩子可记录审计日志
- 支持任意 OpenAI 兼容服务及 --resume/--pack 运行选项

## 适用场景

- 让本地 Ollama 模型调用自己写的 Python 函数
- 需要人工审批高风险工具调用（如重启服务）的场景
- 学习 agent 工具调用循环的实现原理

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L14: tiny-harness is an open source, lightweight agent harness in Python, made for beginners and for developers who want
> L16: If you can write a Python function, you can start, with no heavy framework and no paid API. tiny-harness works with

## 星数曲线

```mermaid
xychart-beta
    title "nangong5421/tiny-harness 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2027-01-01 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e3d3ae8028bc` · [字段定义](../../DATASET.md)*
