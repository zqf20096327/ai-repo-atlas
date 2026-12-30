# surus-lat/benchy

⭐ 12 · Python · 推送 2026-12-12 · [GitHub](https://github.com/surus-lat/benchy) · [官网](https://benchy.lat/) · 组织维护

**用 YAML 声明并执行 AI 基准测试的语义引擎**

Benchy 是用于创建 AI 基准的语义语言与执行引擎：一个 YAML 文件声明程序、评分函数与数据集（B = P,S,D），编译为 JSON IR 后由引擎确定性执行，运行时通过统一的命名输入/输出契约绑定被测 AI-system。内置对 together/bedrock/openai 的模型适配器（需安装 providers extra），支持缓存重放、rubric 评分器与结构化诊断；拒绝隐式归一化、类型强转与默认值注入。依赖仅 PyYAML，以 Python 包形式安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- YAML 声明基准 → 确定性编译为 JSON IR，引擎只消费 IR
- 内置 together/bedrock/openai 适配器，BASE_URL 可指向 vLLM、LM Studio、Ollama 等端点
- 请求级缓存重放，中断的运行可续跑；rubric 评分器与指纹记录
- 严格校验：区分 valid/invalid_output/execution_error 三种状态，失败不并入得分

## 适用场景

- 为自己的问题创建 AI 基准并用同一基准对比不同模型/工作流
- 对发票抽取、分类、翻译、问答等任务做字段级评分
- 在接入真实模型前用离线替身跑通基准测试
- 用 rubric 让模型评分器按加权标准给开放式回答打分

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: A semantic language and execution engine for benchmarking AI programs.
> L8: thing from outside — and its purpose is to help you *create* the benchmark that
> L89: When `ai-system.type` is `model`, benchy selects a built-in adapter and `--adapter`

## 星数曲线

```mermaid
xychart-beta
    title "surus-lat/benchy 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-01 12 → 2026-12-30 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `51e271fcd1ab` · [字段定义](../../DATASET.md)*
