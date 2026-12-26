# edlontech/dsxir

⭐ 17 · Elixir · MIT · 推送 2026-12-10 · [GitHub](https://github.com/edlontech/dsxir) · 个人维护

**给 Elixir 开发者的声明式 LM 编程框架（DSPy 移植）**

DSPy 的 Elixir 移植版，提供类型化签名（Signature）、可组合模块、prompt-as-data 优化器（LabeledFewShot、BootstrapFewShot、MIPROv2、COPRO、SIMBA 等）以及 BEAM 原生并发。LM 通过 Dsxir.configure 在启动时配置，凭证经由 Dsxir.context/2 按请求注入以支持多租户；提供 BestOfN、Refine、Ensemble 等推理时包装器、遥测与成本统计，并以 Livebook 教程（如邮件信息抽取）展示编译 few-shot 流程。以 Hex 依赖形式分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 类型化签名与可组合模块的声明式 LM 编程
- 多种 prompt 优化器（BootstrapFewShot、MIPROv2、SIMBA 等）
- 推理时包装器 BestOfN/Refine/Ensemble/MultiChainComparison
- 多租户按请求凭证与遥测成本统计

## 适用场景

- 在 Elixir/BEAM 项目中构建声明式 LM 程序
- 用优化器对 few-shot 提示做编译调优
- 多租户服务中按请求隔离 LM 凭证与上下文

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: Elixir port of DSPy. Declarative LM programming with typed signatures,
> L42: - Signatures and Modules — typed

## 星数曲线

```mermaid
xychart-beta
    title "edlontech/dsxir 星数(近 6 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-24", "2026-12-26"]
    y-axis "stars" 10 --> 18
    line [11, 14, 15, 16, 17, 17]
```

2026-12-09 11 → 2026-12-26 17（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `2c60a6cda91e` · [字段定义](../../DATASET.md)*
