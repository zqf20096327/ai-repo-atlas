# zhaoxinghua09-cell/silent-failure-catalog

⭐ 11 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/zhaoxinghua09-cell/silent-failure-catalog) · [官网](https://zhaoxinghua09-cell.github.io/silent-failure-catalog/) · 个人维护 · 中文 README

**面向 CI/测试/数据管道/Agent 的静默失效模式编目与检测**

收录 15 种「校验通过但实际未检查」的静默失效模式，按五个家族（空洞校验、缺失未计数、错误证据、漂移判据、过程环境）组织；每条含最小可复现样例、修复配方与阴性对照，并附零依赖的 gate-lint.py 检查器扫描用户自己的门禁。代码 MIT、内容保留所有权利的分层许可；已提交 ITU FG-TIDA 并存档于 Zenodo（DOI 10.5281/zenodo.23301091），引用须以不可变 tag v0.1.3 为准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15 种命名失效模式，按五个家族分类，附共同根因分析
- 每条条目含 <10 行可复现样例、修复配方与阴性对照
- 零依赖 Python 检查器 gate-lint.py 扫描自有门禁，带 --selftest
- checker-mutation.py 变异门禁验证检查器自身有效性

## 适用场景

- 审计 CI 门禁是否存在永不失败的校验
- 为数据管道设计带阴性对照的质量检查
- 给 AI-agent 评测框架查找「假绿」失效模式
- 在论文或标准讨论中引用已命名的失效模式

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: # Silent Failure Catalog
> L5: **A catalog of validation that passes while nothing is being checked.**
> L87: ## Taxonomy — five families

## 星数曲线

```mermaid
xychart-beta
    title "zhaoxinghua09-cell/silent-failure-catalog 星数(近 7 点)"
    x-axis ["2026-10-18", "2026-10-24", "2026-10-27", "2026-11-02", "2026-11-06", "2026-12-21", "2026-12-23"]
    y-axis "stars" 3 --> 12
    line [4, 5, 4, 7, 5, 10, 11]
```

2026-10-18 4 → 2026-12-23 11（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `1def427462ec` · [字段定义](../../DATASET.md)*
