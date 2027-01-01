# Zedda-Labs/Zedda

⭐ 13 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Zedda-Labs/Zedda) · [官网](https://zedda-labs.github.io/Zedda-Documentation/) · 组织维护

**面向 Python 数据工作者的 C++17 流式数据画像/校验/清洗库**

Zedda 是基于多线程 C++17 流式核心的数据画像、契约校验、漂移检测与事务性清洗库，通过 nanobind 提供 Python 绑定。以 mmap 与 Arrow C Data Interface 单遍扫描 CSV/Parquet/Arrow IPC/Feather/pandas/polars 输入，使用 Welford 矩、HyperLogLog 与压缩 Pearson 累加器保持 O(columns) 内存。每个指标标注 EXACT/APPROXIMATE/SAMPLED 等来源属性。功能覆盖终端 EDA、三态数据契约校验、PSI/KS/Wasserstein 漂移比较、ML 就绪评分、dry-run 优先的清洗与 SHA-256 回滚、离线 HTML 报告。需 Python >=3.10,<3.15。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- C++17 流式核心：mmap + AVX-512/AVX2 SIMD 分隔符扫描，单遍统计
- HyperLogLog/单遍 Welford 实现 O(columns) 常量内存
- 三态（PASS/FAIL/INDETERMINATE）证据感知数据契约校验
- dry-run 优先的事务性清洗，原子写入 + 备份 + 审计 + SHA-256 回滚

## 适用场景

- 对多 GB CSV 快速做单遍 EDA 画像而不占满内存
- 在 CI/CD 中对数据集执行契约校验并可选 exit(1)
- 比较训练/测试集漂移（PSI/KS/Wasserstein）评估能否训练
- 安全地自动清洗数据并保留可回滚的审计记录

## 场景标签

`数据分析` `模型评测` `MLOps` · 领域:效率与自动化

## 证据(README 行号)

> L24: **Zedda** is a data profiling, contract validation, drift-detection, and safe data-cleaning library built on a mult
> L34: - **Full Data-Quality Lifecycle:** Go from instant terminal EDA (`profile`), CI/CD data contracts (`validate`), tra
> L168: |**Natural-Language Q&A**|`zd.ask(path, question)`|Offline rule patterns + optional LLM fallback|Optional `[ai]` (

## 星数曲线

```mermaid
xychart-beta
    title "Zedda-Labs/Zedda 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-02 13 → 2027-01-01 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `f012851af063` · [字段定义](../../DATASET.md)*
