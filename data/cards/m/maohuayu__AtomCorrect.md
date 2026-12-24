# maohuayu/AtomCorrect

⭐ 5 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/maohuayu/AtomCorrect) · [官网](https://pypi.org/project/atomcorrect/) · 个人维护 · 中文 README

**面向大气科研的模型偏差校正与评估工具包**

Python 工具包，用于将大气模式（CMAQ/MCIP/WRF 生态）模拟与站点观测对齐，学习残差并输出校正后的浓度预测；提供 mean bias、线性回归、随机森林、可选 XGBoost 等多种方法在同一测试对上的比较（leaderboard.csv），支持时间/空间/joint 三种留出交叉验证与 gap/buffer 规则，并生成 HTML/PDF/Excel 等诊断报告。通过 YAML 配置实验，pip 安装，附合成示例与 EPA EQUATES 真实数据基准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 残差学习式偏差校正：校正后预测加在模拟值上并截断负值
- 时间/空间/joint 三种 holdout 交叉验证，支持 --gap-hours 与 --buffer-km
- alignment_audit 记录未匹配键，防止时区错位被误读为模式误差
- 支持 CMAQ/IOAPI 三文件提取站点序列与多格式诊断报告

## 适用场景

- 把 CMAQ 网格模拟订正到站点观测浓度
- 在同一测试时段上比较多种校正方法误差
- 评估校正模型能否迁移到新站点或新时段
- 为论文实验生成可复现的诊断报告与基准

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L18: Match atmospheric simulations to station observations, learn the residual and evaluate corrected concentrations on 
> L39: By default, `compare` scores raw simulation, mean bias correction, linear regression and random forest. Learners sh
> L189: ## Real-data benchmark · EPA EQUATES

## 星数曲线

```mermaid
xychart-beta
    title "maohuayu/AtomCorrect 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-24"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-19 5 → 2026-12-24 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ad586b31718b` · [字段定义](../../DATASET.md)*
