# ryanpmcintire/nfl_py3

⭐ 17 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/ryanpmcintire/nfl_py3) · 个人维护

**NFL 让分盘覆盖预测的机器学习研究流水线**

以 nflverse 数据集为输入、预测 NFL 让分盘哪一侧覆盖的可复现研究与预测流水线：特征仅使用开赛前可得信息，按时序嵌套走前向验证评估模型，每周通过 nfl-ats CLI 一条命令完成数据摄取、特征构建、回测、预测与发布预测卡。内置 fail-closed 预测安全契约，不一致即中止发布；提供 GitHub Pages 看板与只读容器部署。需要 Python 3.12 与 uv 管理，模型准确率自述接近 50% 抛硬币基线，项目目标即对该基线的强制选择准确率。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每周流水线一条命令完成摄取、回测、预测与发布
- 特征严格限定开赛前信息，按时序走前向验证
- fail-closed 预测安全契约：不一致即中止发布
- 可选接入 The Odds API 获取实时赔率

## 适用场景

- 每周生成 NFL 让分覆盖预测并发布预测卡
- 对体育盘口预测模型做可复现回测
- 为预测池生成逐场强制选择名单

## 场景标签

 · 领域:体育分析/机器学习预测

## 证据(README 行号)

> L3: NFL ATS is a reproducible research and prediction pipeline for estimating which
> L7: and evaluates model choices with nested chronological walk-forward tests.
> L110: The project requires Python 3.12 and uses

## 星数曲线

```mermaid
xychart-beta
    title "ryanpmcintire/nfl_py3 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-13", "2026-12-27"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-11-28 16 → 2026-12-27 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7d7c2bfe12b9` · [字段定义](../../DATASET.md)*
