# matebenyovszky/healing-agent

⭐ 27 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/matebenyovszky/healing-agent) · [官网](https://agentplaybooks.ai) · 个人维护

**给 Python 函数加装饰器，异常时由 AI 生成修复并重跑**

一个代码自愈 Python 库：用装饰器标记函数，函数抛异常时捕获完整上下文（源码、参数、局部变量、traceback），调用 LLM 生成修复，备份原代码后应用修复并重跑；失败时重新抛出原异常。支持数据漂移场景的加载器适配、Pydantic/jsonschema 等校验契约作为修复依据、无法修复时向 GitHub 开 issue、成功修复以草稿 PR 提交。发送前做密钥脱敏，每次修复前备份，支持 AUTO_FIX=False 仅提案模式。明确声明不适用于生产环境。Python 3.10–3.13，pip 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 装饰器式集成：导入、装饰、运行即可用
- 多 provider 支持（Azure OpenAI/OpenAI 兼容端点/Anthropic/Ollama），修复前密钥脱敏
- 数据漂移治愈：新旧数据格式同时可用，缺失必需字段时拒绝编造
- 不可修复时去重开 GitHub issue，可修复时以草稿 PR 交付

## 适用场景

- 无人值守的定时作业运行出错时自动生成修复
- 上游 CSV/API 字段重命名或结构变化后让数据加载器继续工作
- 只想获得修复提案而不自动应用代码变更

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L11: Healing Agent is a deliberately small code-healing library: decorate a Python function, and when it raises, an AI a
> L20: - 💡 AI-generated fixing hints and repaired code, multi-provider (Azure OpenAI, OpenAI and any OpenAI-compatible end

## 星数曲线

```mermaid
xychart-beta
    title "matebenyovszky/healing-agent 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-09", "2026-12-25"]
    y-axis "stars" 25 --> 28
    line [26, 27, 27]
```

2026-11-26 26 → 2026-12-25 27（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c349e87be27e` · [字段定义](../../DATASET.md)*
