# scitix/sieval

⭐ 12 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/scitix/sieval) · 组织维护

**面向模型交付流程的 LLM 质量评测框架**

SiEval 是一个模型交付质量验证系统，覆盖训练→转换→推理→评测全链路。核心机制包括异步流式评测引擎、多轮反馈的迭代评测循环、分片持久化以支持崩溃恢复，以及基于 YAML 的批量评测配置（含模型派生与配额分配）。推理编排支持 vLLM、SGLang 后端抽象，内置输出质量与性能异常检测规则及阶段计时、token 用量等性能剖析。评测任务覆盖语言、知识、逻辑、数学、代码、agent 六大类，按版本随构建发布。要求 Unix、Python ≥ 3.12。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 异步流式评测引擎与多轮反馈迭代循环
- 分片 append-only 持久化，支持崩溃恢复与断点续跑
- recipe 驱动的推理编排，vLLM/SGLang 后端抽象与自动解析
- 内置输出质量、性能、正确性异常检测与阶段/token 剖析

## 适用场景

- 对 SFT/转换后的模型检查点做交付前的批量评测验收
- 通过已上线 endpoint 对外部服务运行基准评测
- 统一管理评测用推理服务的启动、日志与停止

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: SiEval is a **model delivery quality verification system** with an asynchronous streaming evaluation engine, iterati
> L13: - **Inference orchestration** — recipe-driven inference with auto-resolve and backend abstraction (vLLM, SGLang)
> L10: - **Broad benchmark coverage** — spanning the six top-level categories of the shipped taxonomy: language, knowledge

## 星数曲线

```mermaid
xychart-beta
    title "scitix/sieval 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-04 12 → 2027-01-02 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `12c134361e88` · [字段定义](../../DATASET.md)*
