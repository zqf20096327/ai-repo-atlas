# J-Tech-sa/J-Decision

⭐ 20 · TypeScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/J-Tech-sa/J-Decision) · [官网](https://starify.thej.sa/) · 组织维护

**给本地 LLM 加校准与合规门控的英/阿双语决策控制平面**

将兼容的本地模型（llama.cpp/vLLM/Ollama）或自带 J-Decision-4B 权重封装为输出 0 token 的确定性决策引擎：通过 conformal prediction（LAC/LTT）做选择性弃权，用 PCA 残差做 OOD 检测，内置沙特 PDPL Art.29、ZATCA Phase-2、NCA ECC-2 确定性规则与后量子审计。提供 npm/PyPI 包、CPU/Vulkan/CUDA 二进制与 GHCR 容器，默认零 WAN 出网、零第三方运行时依赖；支持 4B→12B/32B 本地级联升级。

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

- 在受限 schema 上计算精确 log-probability，实现 0 输出 token 的校准决策（SAC@1%/5%、LAC conformal sets）
- pca_residual OOD 流形检测，在陌生或对抗输入上弃权
- 零 token 确定性合规规则：PDPL Art.29、ZATCA Tags 1..9、NCA ECC-2:2024、提示注入双语否定对等检查
- 分层级联 createTieredDecisionCascade：不确定/OOD/复杂案例 fail-closed 升级到更大本地模型

## 适用场景

- 沙特企业需要在离线环境下做带合规门控的英/阿双语风险判定
- 给现有本地模型补充弃权、校准与 OOD 防线
- 对跨境数据出网有零流量要求的部署场景

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L20: **Turn any compatible local model (`llama.cpp`, `vLLM`, `Ollama`) or `J-Decision-4B` into a calibrated, risk-bounde
> L35: - **Mathematical Selective Abstention (`SAC@1%` / `SAC@5%` & Conformal Sets):** Computes exact candidate log-probab
> L37: - **Zero-Token Deterministic Compliance & Authorization Rules:** Enforces **Saudi PDPL Article 29** cross-border & 

## 星数曲线

```mermaid
xychart-beta
    title "J-Tech-sa/J-Decision 星数(近 6 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-17", "2026-12-20"]
    y-axis "stars" 2 --> 21
    line [3, 14, 18, 19, 20, 20]
```

2026-12-07 3 → 2026-12-20 20（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `26ce266d5262` · [字段定义](../../DATASET.md)*
