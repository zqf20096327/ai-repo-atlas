# pallakatos/neurogit-gfn

⭐ 4 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/pallakatos/neurogit-gfn) · [官网](https://pallakatos.github.io/neurogit-gfn/demo/) · 个人维护

**为开源权重 LLM 做 Git 式知识编辑与回滚的工具**

面向开源权重模型的定向知识/行为编辑工具：将结构化规则（过时 SDK 同步、包废弃、记忆字符串屏蔽、工具调用默认值）编译为标准 .safetensors LoRA 适配器（0 优化步），不重训练。附离线规则台账，提供 gfn compile/blame/revert 实现逐条规则的归因与选择性撤销。适配器可经 PEFT 或 vLLM 的 --enable-lora 加载，推理时零 gfn 代码运行。限制：短结构化更新（20 规则召回率 15.0%–61.7% 跨 1B–14B），不适用于开放式散文生成。Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 规则编译为标准 .safetensors 适配器，无需重训练
- gfn blame 反事实规则归因与 gfn revert 选择性撤销
- 以 vLLM LoRA 或 export-merged 合并模型方式上线
- 提供 10-pillar 企业套件基准与已知边界文档

## 适用场景

- SDK 或包生态变更后同步开源模型的过时知识
- 安全事件期间对包做虚拟修补后按规则回滚
- 屏蔽模型输出中的记忆凭据与逐字引用

## 场景标签

 · 领域:LLM 基础设施/模型编辑

## 证据(README 行号)

> L4: Compile targeted updates into standard `.safetensors` weights without retraining, rank which rule shaped an output (
> L44: - **Standard `.safetensors` weights on the server:** Loads into stock `PEFT` or `vLLM` (`0` optimizer steps, `0` cu
> L57: Requires Python `3.11+` (`Apple Silicon`, `CUDA`, or `CPU`). First run downloads `Qwen/Qwen2.5-1.5B-Instruct` (~3 G

## 星数曲线

```mermaid
xychart-beta
    title "pallakatos/neurogit-gfn 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-09", "2026-12-11"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-06 3 → 2026-12-11 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `ede5b07fec79` · [字段定义](../../DATASET.md)*
