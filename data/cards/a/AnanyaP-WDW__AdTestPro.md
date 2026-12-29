# AnanyaP-WDW/AdTestPro

⭐ 18 · Python · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/AnanyaP-WDW/AdTestPro) · [官网](https://adtest.pro) · 个人维护

**用 AI 合成受众预测试广告创意，输出可溯源评分与 PDF 报告**

自托管的广告创意合成测试工具：上传图片广告、横幅或设计稿，由 1–25 个 AI persona 组成的覆盖面板在 10 个锚定 1–5 量规（每次最多选 5 个）上独立作答，纯 Python 冻结均值、分布与分歧标记后再做综合，观察与解读分离并要求图像区域引用，防止编造。支持同面板合成 A/B 测试（Sign test、Wilcoxon 等非参数统计）、多模型轮换去偏、SQLite 审计留痕与 PDF 报告导出。需自备 provider API key，定位为人工研究的初筛信号而非替代。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 1–25 个合成 persona 覆盖面板，10 个锚定量规评分，分数由纯 Python 计算冻结
- 合成 A/B 测试：同面板配对、位置交换盲评、Sign/Wilcoxon/Holm-Bonferroni/bootstrap 统计
- 多供应商模型轮换去偏（ADTESTPRO_MODELS），每次调用记录模型 ID 于审计凭证
- 自托管，密钥存于本地文件或 OS keychain，默认仅绑定 127.0.0.1

## 适用场景

- 投放前用合成受众快速初筛广告创意方向
- 在相同 persona 面板上做创意 A/B 对比测试
- 在委托人工调研前筛选最强候选方案

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L8:  Screen ads, display banners, and design comps against a coverage panel of 1–25 AI personas,
> L32: > **Honest label.** AdTestPro produces schema-valid, evidence-linked ad evaluations.
> L78: |**Synthetic A/B creative testing**|Compare Creative A vs. Creative B on the **exact same coverage panel** (`/ab` o

## 星数曲线

```mermaid
xychart-beta
    title "AnanyaP-WDW/AdTestPro 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-22", "2026-12-29"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-11-30 17 → 2026-12-29 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `fc4a96473f0b` · [字段定义](../../DATASET.md)*
