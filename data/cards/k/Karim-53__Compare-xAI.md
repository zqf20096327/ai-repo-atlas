# Karim-53/Compare-xAI

⭐ 14 · Jupyter Notebook · Apache-2.0 · 推送 2026-11-20 · [GitHub](https://github.com/Karim-53/Compare-xAI) · [官网](https://karim-53.github.io/cxai/) · 个人维护

**给数据科学家的可解释AI方法功能测试基准**

Compare-xAI 用一组功能性单元测试对特征归因类可解释方法（SHAP、LIME、MAPLE、Archipelago 等）做可复现比较，每个测试编码一条终端用户对解释的具体期望。输出三项指标：可理解性、可移植性与平均执行时间；全部数据、结果与 SQLite 导出随仓库发布，完整套件在 CPU 上约 4 小时跑完。提供交互式结果网站，可扩展加入新解释器或新测试，配套论文 arXiv:2207.14160。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 黑盒功能测试逐条验证解释方法是否满足终端用户要求
- 三项可比指标：Comprehensibility、Portability、平均执行时间
- 数据、结果与 SQLite 导出随仓库提供，全套件 CPU 约 4 小时复现
- 约 4 步即可新增解释器或测试

## 适用场景

- 在多个 xAI 方法之间做证据化选型对比
- 复现论文中的可解释性方法评估实验
- 向基准贡献新的解释算法或测试用例

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L8: `Compare-xAI` benchmarks feature-attribution / feature-importance explainability methods (SHAP, LIME, MAPLE, Archipe
> L22: - 📊 **3 comparable metrics** — Comprehensibility, Portability, and Average execution time (see FAQ).

## 星数曲线

```mermaid
xychart-beta
    title "Karim-53/Compare-xAI 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-02 14 → 2027-01-01 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ea09a206f07b` · [字段定义](../../DATASET.md)*
