# eracle/OpenOutFind

⭐ 54 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/eracle/OpenOutFind) · [官网](https://openoutreach.app) · 个人维护

**自托管 CLI：为 B2B 销售生成带理由的潜在客户 CSV**

自托管的开源线索发现工具：用户输入产品描述与目标市场，LLM 生成检索式并从持牌数据源（BetterContact Lead Finder）分页拉取企业画像，逐个对照从描述学到的 ICP 出具书面理由的合格判定；嵌入模型上的高斯过程根据判定学习并选择下一个评估对象。运行结束输出 CSV，字段与 Instantly/Smartlead 导入器对齐，另提供 JSON Lines 输出与状态查询命令。自身不发邮件；邮件查找为按命中计费的付费接口，可切换 Apollo。需要 LLM API key 与 BetterContact key，无容器要求。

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

- LLM 逐人判定并写出入选理由，理由随 CSV 导出
- 高斯过程（画像嵌入）主动学习选择下一个评估对象
- CSV 列名与 Instantly/Smartlead 导入格式对齐，免列映射
- 无浏览器、无社交账号、无爬取，检索免费、付费查找按命中计费

## 适用场景

- 为冷邮件工具生成带理由的合格线索清单
- 通过修改产品描述修正 ICP 判定并重新导出
- 用 JSON Lines 输出把线索管道接到自有发送流程

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L20: OpenOutFind is a **self-hosted, open-source lead finder that qualifies for you**. You describe your product and you
> L39: 4. **An LLM qualifies each candidate** against your ICP and **writes down why**. A model of your ICP (Gaussian Proc
> L116: - ⚡ **One-command setup** — `uvx --from openoutfind outfind find 10`, configured by four environment variables, no

## 星数曲线

```mermaid
xychart-beta
    title "eracle/OpenOutFind 星数(近 17 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 21 --> 57
    line [24, 33, 36, 37, 40, 41, 42, 43, 44, 46, 48, 49, 50, 51, 53, 54, 54]
```

2026-11-07 24 → 2026-12-07 54（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `e9aecf7dcb84` · [字段定义](../../DATASET.md)*
