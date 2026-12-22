# ayushk-spec/sentry-cross-bank-mule-detection

⭐ 4 · Python · 推送 2026-12-19 · [GitHub](https://github.com/ayushk-spec/sentry-cross-bank-mule-detection) · 组织维护

**跨银行僵尸账户网络检测原型：合成数据+可解释风险评分+调查仪表盘**

HACKDAY 2.0 FIN06 题目的研究原型：生成可复现的合成银行数据（2-20 家银行、含六种植入洗钱模式与刻意的高流量合法账户硬负样本），用行为引擎（22 特征、Isolation Forest）与图引擎（PageRank、流模式检测、Louvain 社区）合并为 0-100 风险评分和原因码；在单银行视图与共享伪匿名视图上运行同一检测代码以量化可见性差异；提供交互式仪表盘、人工复核案例与只追加审计日志；评估模块单独读取隐藏标签计算 precision/recall/F1。FastAPI+React 实现，仅使用合成数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 行为引擎（Isolation Forest）+图引擎（PageRank/流模式/Louvain）合成 0-100 可解释风险评分与原因码
- 单银行视图与跨银行共享视图用同一代码对比，量化数据可见性对检测的影响
- 合成生成器植入六种欺诈模式与合法硬负样本，按账户类型报告误报
- 人工复核工作流与只追加审计日志、CSV 导出

## 适用场景

- 在合成数据上研究跨机构洗钱网络的可检测性
- 演示银行数据共享视图对识别跨行资金链的影响
- 作为反洗钱检测引擎与评估流程的原型参考

## 场景标签

 · 领域:金融科技/反洗钱检测

## 证据(README 行号)

> L58: 2. **Detect** suspicious accounts with two engines: a **behavioural engine** (how does this account act compared wi
> L90: |**Detection**|Behavioural engine: 22 account features, Isolation Forest anomaly score, seven behavioural indicator
> L211: - **Isolation Forest** (scikit-learn, 200 trees, `random_state=42`) finds accounts whose overall profile is unusua

## 星数曲线

```mermaid
xychart-beta
    title "ayushk-spec/sentry-cross-bank-mule-detection 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-21 4 → 2026-12-22 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `2879b1ee3fe5` · [字段定义](../../DATASET.md)*
