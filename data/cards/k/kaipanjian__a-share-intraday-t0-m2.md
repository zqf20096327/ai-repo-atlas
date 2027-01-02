# kaipanjian/a-share-intraday-t0-m2

⭐ 14 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/kaipanjian/a-share-intraday-t0-m2) · [官网](https://kaipanjian.github.io/a-share-intraday-t0-m2/) · 组织维护 · 中文 README

**量化开发者的 A 股日内做 T 因果信号模型框架**

面向 A 股日内 T+0 场景的开源信号引擎：以 LightGBM 三层 GBDT 为主信号、纯规则 Classic Rule V2 为辅信号，融合输出买卖点与共振标记，共 208 维特征。核心机制为严格因果（只读取已闭合 K 线、不重绘）与 4 份模型资产 SHA-256 校验。提供 TypeScript 零依赖运行时与 Python 参考包，28/28 跨语言一致性测试对齐。适用于量化开发与回测研究，README 声明不构成投资建议，且不含实盘成本模拟。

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

- 严格因果零未来函数：截断未来 K 线后已输出信号不漂移
- 双引擎融合（GBDT 主信号 + 纯规则辅信号）与共振标记
- TypeScript 零第三方依赖运行时 + Python 参考包 28/28 跨语言对齐
- 4 份冻结模型资产 SHA-256 强校验，防缺失与篡改

## 适用场景

- 作为基础框架做日内做 T 策略回测与二次开发
- 叠加自定义因子或重新训练自己的模型
- 用内置回放终端逐分钟验证信号因果一致性

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L5: **A 股 1 分钟双引擎融合日内做 T（T+0）量化信号模型 · 严格因果零未来函数（TypeScript + Python）**
> L51:  - **Layer-3（盘中 1 分钟微观波形 + 双头决策）**：208 维特征（128 维 V6 盘中特征 + 39 维 L1 + 15 维 L2 + 26 维因果 ZigZag/N 字/W 底/收敛突破/反 T 形态），配

## 星数曲线

```mermaid
xychart-beta
    title "kaipanjian/a-share-intraday-t0-m2 星数(近 3 点)"
    x-axis ["2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-30 13 → 2027-01-02 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `f68cdc118d6b` · [字段定义](../../DATASET.md)*
