# Vaishnaviapshetty/PhishGuard

⭐ 9 · Python · 推送 2026-11-19 · [GitHub](https://github.com/Vaishnaviapshetty/PhishGuard) · 个人维护

**检测钓鱼邮件的机器学习 Web 应用**

基于 Flask 与 scikit-learn 的邮件钓鱼检测 Web 应用：用户提交邮件文本，训练好的模型输出 phishing-like/legitimate-like 分类与钓鱼概率分数，配合规则式 URL 威胁分析（HTTP、短链、IP、仿冒域名等）与四级风险评分，识别紧急话术与敏感信息请求等可疑指标。扫描历史存于 SQLite，仪表盘展示统计图表，可下载 HTML 与 PDF 分析报告。README 明确定位为教学项目，不可替代企业邮件安全系统，生产使用前需进一步安全测试。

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

- 机器学习模型输出钓鱼概率分数与分类结果
- 规则式 URL 威胁分析与四级风险评分（LOW–CRITICAL）
- 扫描历史存入 SQLite，仪表盘展示分类统计图表
- 生成可下载的 HTML 与 PDF 分析报告

## 适用场景

- 检测可疑邮件是否为钓鱼邮件并查看依据
- 查看邮件中 URL 的风险等级分析
- 通过仪表盘查看扫描历史与统计

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: PhishGuard is a machine-learning-based web application designed to identify potentially malicious phishing emails. I
> L9: - **Machine Learning Detection:** Classifies email content as phishing-like or legitimate-like using a trained machi
> L38: 3. The trained machine learning model predicts the email category.

## 星数曲线

```mermaid
xychart-beta
    title "Vaishnaviapshetty/PhishGuard 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-12", "2026-12-13"]
    y-axis "stars" 7 --> 10
    line [8, 9, 9]
```

2026-12-05 8 → 2026-12-13 9（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `2f6bb64ea9dd` · [字段定义](../../DATASET.md)*
