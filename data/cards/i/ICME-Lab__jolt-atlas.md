# ICME-Lab/jolt-atlas

⭐ 86 · Rust · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/ICME-Lab/jolt-atlas) · [官网](https://blog.icme.io/sumcheck-good-lookups-good-jolt-good-particularly-for-zero-knowledge-machine-learning/) · 组织维护

**为 ONNX 模型推理生成可验证证明的研究型 zkVM**

由 ICME Labs 在 a16z Crypto 的 Jolt 基础上改造的 zkVM：输入 ONNX 模型与数据，执行推理并生成证明，验证耗时远小于证明耗时。支持 transformer 类模型（Qwen2-0.5B、GPT-2、BGE）在 CPU 上秒级完成证明，采用定点算术与 sumcheck/lookup 机制，无浮点运算。README 声明其为研究原型，未经审计，证明尚不具备零知识性（模型、输入、输出对验证者公开），且许可证限定为 ICME 内部测试与评估用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 为 ONNX 模型推理生成精确证明并在 CPU 上秒级验证
- 34 个 ONNX 算子 lowering，定点算术无浮点
- 仓库含多个 crate：导入器、执行器、证明器、验证器等
- 内置测试套件覆盖算子面、可靠性扫描与模型 zoo

## 适用场景

- 验证某个 ONNX 模型确实在给定输入上正确运行
- 对 transformer 模型推理结果做可验证计算
- 研究 sumcheck/lookup 类证明系统的实现

## 场景标签

 · 领域:密码学/可验证计算

## 证据(README 行号)

> L9: Jolt Atlas proves that an ONNX model was run correctly on a given input. Give it a model and an
> L21: > Jolt Atlas is a research prototype. It has not been audited, its proof format changes without
> L175: Jolt Atlas is **not open source**. It is licensed by ICME for internal testing and evaluation;

## 星数曲线

```mermaid
xychart-beta
    title "ICME-Lab/jolt-atlas 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-12", "2026-12-18", "2026-12-31", "2027-01-02"]
    y-axis "stars" 82 --> 87
    line [83, 84, 85, 86, 86]
```

2026-12-03 83 → 2027-01-02 86（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `2bf091b951a0` · [字段定义](../../DATASET.md)*
