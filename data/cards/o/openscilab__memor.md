# openscilab/memor

⭐ 70 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/openscilab/memor) · 组织维护

**为开发者提供 LLM 会话历史的结构化存储与复用库**

Python 库，将用户提示与模型响应抽象为 Prompt/Response/Session 对象，记录温度、token 数、随机种子、推理耗时等元数据，生成可复现的会话日志。采用模型无关设计，支持在不同 LLM 之间保持上下文迁移会话，并可筛选、序列化、保存与共享会话片段。附带 PromptTemplate 模板类，支持版本管理、Jinja/FORMAT 渲染引擎与预置模板。通过 PyPI 或源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Prompt/Response/Session 三层抽象结构化存储会话历史
- Response 记录温度、top-k/top-p、seed、GPU、推理时间等元数据
- 模型无关设计支持跨 LLM 迁移会话上下文
- PromptTemplate 支持 JSON 持久化与 Jinja/FORMAT 渲染

## 适用场景

- 为 LLM 应用保存可复现的对话日志
- 在不同模型间转移并延续会话上下文
- 管理可复用、可版本化的 prompt 模板

## 场景标签

`提示工程` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11: With Memor, users can store their LLM conversation history using an intuitive and structured data format.
> L15: Because of the model-agnostic design, users can begin a conversation with one LLM and switch to another keeping the
> L19: In a nutshell, Memor makes it easy and effective to manage and reuse conversations with large language models.

## 星数曲线

```mermaid
xychart-beta
    title "openscilab/memor 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-15", "2027-01-02"]
    y-axis "stars" 68 --> 71
    line [69, 70, 70]
```

2026-12-04 69 → 2027-01-02 70（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `a522e52817e6` · [字段定义](../../DATASET.md)*
