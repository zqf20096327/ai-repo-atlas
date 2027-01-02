# Bhartendu-Kumar/RADAR

⭐ 24 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Bhartendu-Kumar/RADAR) · 组织维护

**给 LLM 置信度做校准与审计的研究工作流，应对分布偏移**

论文《Are You Sure Your LLM Is Sure?》的参考实现，将置信度可靠性工作组织为四步：PAIC 修复标量置信度、配对 betting 检验决定是否采纳修复、特征感知的聚类核审计、可选审查策略认证。统计核心不调用模型、不下载权重、不需要 GPU，直接读取 CSV/Parquet 表；可选的 `radar collect` 层通过多家 API 或本地 Transformers 采集置信度与特征。提供 CLI 与 Python API，产物默认私有并带摘要校验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PAIC 无标签目标提示下拟合单调置信度映射
- 配对 betting 检验控制修复采纳的假阳性
- `radar collect` 覆盖原生 API、OpenAI 兼容端点与本地 Transformers
- 运行产物默认私有、SHA-256 摘要校验、`radar verify/compare` 完整性检查

## 适用场景

- 评估 LLM 输出置信度在分布偏移下的可靠性
- 采集模型置信度与特征并校准后再部署
- 对校准后的模型做特征对齐的残余误差审计
- 离线/气隙环境下复现论文工作流

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L23: The statistical core does not call an LLM provider, inspect cloud settings,
> L7: This repository is the public, data-first reference implementation of the
> L30: > **Release status:** `0.6.0` adds explicit deployment classes and

## 星数曲线

```mermaid
xychart-beta
    title "Bhartendu-Kumar/RADAR 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 24
    line [11, 12, 23, 23]
```

2026-12-30 11 → 2027-01-02 23（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `64d426fcfe0c` · [字段定义](../../DATASET.md)*
