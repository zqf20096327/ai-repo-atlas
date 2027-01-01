# jrvrc/open-neural-bus

⭐ 26 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/jrvrc/open-neural-bus) · [官网](https://jrvrc.github.io/open-neural-bus/) · 个人维护

**给冻结 Transformer 骨干挂载可热插拔 .nmod 专家卡匣的开放 ABI**

ONB 定义一套开放二进制接口规范（ONB-0.1）与运行时：保持骨干冻结，通过 256 维规范总线按 token 自路由挂载宽度无关的 .nmod 卡匣，声明 0.0000% 空闲困惑度漂移。五平面架构覆盖冻结主干传感器读出、grounding/schema、Modulator×Constraint 组合执行、解码后 sanity gate 与非破坏性 SQLite 治理。面向需要在同一冻结主机上挂载、交换多领域能力（机器人/CAD/DevOps 等 Copilot）的开发者，提供 PyPI 安装、onb forge 编译命令与可选 vLLM V1 插件，附带多个 Hugging Face 卡匣包与演示 Space。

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

- 五平面标准化架构（冻结主干、grounding、组合执行、防火墙、工具治理）
- .nmod 卡匣开集零重训练挂载与同家族跨宽度迁移（0.5B→1.5B）
- vLLM V1 out-of-tree 插件在 vllm 0.10.2 上实测认证
- SECURITY_OVERRIDE 早退与 deterministic fail-closed 安全拦截

## 适用场景

- 在同一冻结 LLM 主机上挂载多领域专家卡匣而不改权重
- 为机器人/CAD/DevOps Copilot 场景复用统一推理接口
- 需要确定性安全拦截与 SQLite 策略回滚的 agent 部署

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: 1. **Frozen Trunk (`0 → L_fork`) + `onb.fork.v2`:** multimodal `inputs_embeds` and text share one universal `KV[0..
> L23: **A 256d plugin ABI (`ONB-Canon-v1`) plus an N-reader / 1-writer deterministic controller for frozen LLMs.** ONB ke

## 星数曲线

```mermaid
xychart-beta
    title "jrvrc/open-neural-bus 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 11 --> 27
    line [12, 18, 21, 24, 26, 26]
```

2026-12-24 12 → 2027-01-01 26（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `611160886d26` · [字段定义](../../DATASET.md)*
