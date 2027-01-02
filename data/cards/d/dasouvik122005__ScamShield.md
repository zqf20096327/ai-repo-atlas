# dasouvik122005/ScamShield

⭐ 13 · Jupyter Notebook · MIT · 推送 2026-08-10 · [GitHub](https://github.com/dasouvik122005/ScamShield) · [官网](https://scamshield-w5dh.onrender.com/) · 个人维护

**求职者的 AI 假招聘检测平台：实时计算职位信任分**

面向求职者的招聘信息风险评估 Web 平台（Flask + Python 3.12）：对职位描述做 NLP 文本分类，扫描 URL 的 SSL 协议与可疑托管域，核对公司注册后缀与招聘者联系方式，按 7 阶段验证流水线在 5 个信任支柱上汇总为 0-100% 信任分。文本模型为 TF-IDF + SGDClassifier（SMOTE 平衡），表格模型为 RandomForest，二者软投票融合；低于 50% 会被标记为高风险并阻止申请。安装需先训练模型再启动 Flask 服务器。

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

- 5 信任支柱 × 7 阶段验证流水线输出 0-100% 信任分
- TF-IDF + SGD 文本分类与 RandomForest 表格分类的加权软投票融合
- URL 钓鱼扫描（SSL、免费托管、短链域名）与招聘者行为检查
- 从主流招聘网站自动抓取职位标题、公司与描述

## 适用场景

- 提交个人信息前评估招聘职位是否为骗局
- 检测职位描述中的紧急话术和个人邮箱等可疑信号
- 扫描招聘链接的域名与协议安全性

## 场景标签

`网页抓取` `网络安全` · 领域:效率与自动化

## 证据(README 行号)

> L16: **ScamShield** is an advanced, real-time AI/ML platform designed to protect job seekers from fraudulent employment 
> L28: - **5-Pillar Trust Engine**: Employs a multi-faceted verification pipeline incorporating machine learning and heuri
> L44: 1. **🧠 NLP Text Analysis**:

## 星数曲线

```mermaid
xychart-beta
    title "dasouvik122005/ScamShield 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-31 12 → 2027-01-02 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `3b055ed125bb` · [字段定义](../../DATASET.md)*
