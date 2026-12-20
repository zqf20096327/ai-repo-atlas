# lunarstack-co/agentling

⭐ 26 · Python · MIT · 推送 2026-11-06 · [GitHub](https://github.com/lunarstack-co/agentling) · [官网](https://agentling.dev) · 组织维护

**Python 开发者的最小 agent 工具调用循环引擎，可接任意模型**

为想自己掌控 agent 代码的开发者提供工具调用循环核心：类型化记忆（可保存/恢复）、流式事件、中断与恢复、不重复调用工具的重试机制。模型通过带 stream() 方法的任意对象接入，工具为普通函数经 @tool 装饰生成 JSON Schema。不带任何模型适配器，需从 examples/providers/ 复制；唯一运行时依赖 pyyaml，异步运行，需 Python 3.11+。当前为 alpha（0.x），API 可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 工具调用循环单文件实现，含重试、中断/恢复、错误回传模型
- 模型不可知：任何带 stream() 方法的对象即可接入
- 类型化记忆支持 JSON 序列化保存与跨进程恢复
- check_model 工具校验模型适配器是否符合契约

## 适用场景

- 不用框架、自建 agent 应用并掌控循环代码
- 接入 OpenAI 兼容服务器或 Ollama 本地模型构建 agent
- 需要中断长任务并在之后恢复的场景

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: A small agent engine for Python: the tool-calling loop, typed memory and
> L51: To use a real model, swap `ScriptedModel` for an adapter. Agentling ships none;

## 星数曲线

```mermaid
xychart-beta
    title "lunarstack-co/agentling 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-21 26 → 2026-12-20 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9241de81c3b9` · [字段定义](../../DATASET.md)*
