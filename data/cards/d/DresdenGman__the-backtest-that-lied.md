# DresdenGman/the-backtest-that-lied

⭐ 22 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/DresdenGman/the-backtest-that-lied) · 个人维护

**A股ML策略失效的实证复盘：一份负面结果研究报告**

以证据驱动的复盘项目，记录作者构建、验证并最终否决一个A股机器学习日频OHLCV预测信号的完整过程：通过六阶段实验、200+次LightGBM拟合、3折walk-forward验证、5种交易成本场景与Newey-West/bootstrap统计检验，揭示目标泄漏、成本执行与流动性集中导致信号无法转化为可执行策略。项目以静态网页形式发布证据链，提供本地复现脚本与证据校验工具；原始市场数据与模型训练环境不可再分发，研究结论已正式终止该技术路线。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- IC 0.94→0.10 的目标泄漏修复前后对比
- 3折walk-forward验证、20种子LightGBM集成与预注册决策门
- ADV20流动性五分位分解与5种交易成本场景
- 本地无依赖复现：serve.py + 证据校验脚本与单元测试

## 适用场景

- 量化研究入门者学习数据泄漏与过拟合的实际案例
- 为策略研究流程设计预注册验证门与终止准则
- 复现并核验报告中各指标与证据的一致性

## 场景标签

`金融量化` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5: A research project demonstrating that clean negative results are more valuable than profitable-looking lies.
> L11: Daily OHLCV features contain genuine cross-sectional ranking information concentrated in the lowest-liquidity A-sha

## 星数曲线

```mermaid
xychart-beta
    title "DresdenGman/the-backtest-that-lied 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-17"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-12-12 22 → 2026-12-17 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `8905e8276476` · [字段定义](../../DATASET.md)*
