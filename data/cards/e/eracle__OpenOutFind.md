# eracle/OpenOutFind

⭐ 64 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/eracle/OpenOutFind) · [官网](https://openoutreach.app) · 个人维护

**自托管 CLI：按产品描述发现并合格化 B2B 线索，输出带理由的 CSV**

从 OpenOutreach 抽出的线索查找核心。用户提供产品描述与目标市场，LLM 生成搜索语句并从许可数据源（BetterContact Lead Finder）翻页发现候选，再由 LLM 逐人对照 ICP 判定并写出理由；嵌入模型上的高斯过程按判定学习并选择下一批判定对象（作者声明该主动学习回路尚未证明优于随机）。输出 CSV，列名对齐 Instantly/Smartlead 导入器；邮件查找为付费信用点消费并有置信度门控。运行需 LLM API key 与 BetterContact key，无浏览器、无社交账号、无抓取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 逐条判定线索契合度并写出每人入选理由
- best-first 主动搜索策略与高斯过程 ICP 学习回路（作者声明尚未验证优于随机）
- CSV 列名与 Instantly/Smartlead 导入器对齐，免列映射
- 无邮箱发送功能，导出为单向边界

## 适用场景

- 为冷邮件工具生成带理由的合格线索名单
- 通过修改产品描述迭代修正线索判定
- 只查地址时按置信度门控付费查找以控制花费

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L20: OpenOutFind is a **self-hosted, open-source lead finder that qualifies for you**. You describe your product and you
> L39: 4. **An LLM qualifies each candidate** against your ICP and **writes down why**. A model of your ICP (Gaussian Proc

## 星数曲线

```mermaid
xychart-beta
    title "eracle/OpenOutFind 星数(近 12 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 50 --> 65
    line [51, 53, 54, 55, 57, 58, 59, 60, 61, 63, 64, 64]
```

2026-12-04 51 → 2027-01-02 64（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `b55adeca14a2` · [字段定义](../../DATASET.md)*
