# edlontech/dsxir

⭐ 18 · Elixir · MIT · 推送 2026-12-29 · [GitHub](https://github.com/edlontech/dsxir) · 组织维护

**Elixir 版 DSPy：声明式 LM 编程与提示优化框架**

DSPy 的 Elixir 移植，提供类型化签名（typed signatures）、可组合模块、prompt-as-data 优化与 BEAM 原生并发。开发者通过 Dsxir.configure 配置 LM 与适配器，声明签名组成程序后运行；凭证经 context 按请求传递以支持多租户。内置 BestOfN、Refine 等推理时包装器，以及 BootstrapFewShot、MIPROv2、SIMBA 等多种优化器，另提供 LM 磁盘缓存、遥测与 Livebook 教程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 类型化签名与可组合模块的声明式 LM 编程
- 多种优化器：BootstrapFewShot、MIPROv2、COPRO、SIMBA 等
- BestOfN/Refine/Ensemble 等推理时 reward-sampling 包装器
- 按请求凭证的多租户支持与可选 LM 磁盘缓存

## 适用场景

- 在 Elixir/BEAM 项目中构建声明式 LLM 程序
- 用少样本优化器编译改进提示
- 多租户服务中按请求隔离 LM 凭证与上下文

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: Elixir port of DSPy. Declarative LM programming with typed signatures,
> L46: - Optimizers — `LabeledFewShot`,
> L51: - Multi-tenant — per-request credentials,

## 星数曲线

```mermaid
xychart-beta
    title "edlontech/dsxir 星数(近 7 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-24", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 19
    line [11, 14, 15, 16, 17, 18, 18]
```

2026-12-09 11 → 2027-01-02 18（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `5ff5940b502c` · [字段定义](../../DATASET.md)*
