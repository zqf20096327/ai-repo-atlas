# Akshay-M-Gupta/PhishGuard-Smart-phishing-link-detection-and-risk-awareness.

⭐ 3 · Python · 推送 2026-12-29 · [GitHub](https://github.com/Akshay-M-Gupta/PhishGuard-Smart-phishing-link-detection-and-risk-awareness.) · 个人维护

**面向普通用户检测可疑 URL 钓鱼风险的 Django 应用**

基于 Django 与 scikit-learn 构建的钓鱼链接检测 Web 应用，结合机器学习与规则信号评估 URL：词法/仿冒域名 ML 概率、HTTP 与 HTTPS 传输加密检查、实时 TLS 证书校验、RDAP 域名注册信息查询及可选威胁情报（Google Safe Browsing）。内置 SSRF 防护与限流，仅执行 TLS 握手而不下载远程页面。模型使用 UCI PhiUSIIL 数据集训练，提供 PDF/CSV 报告与 REST API。作者标注为研究型功能 MVP。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 混合式检测：ML 钓鱼概率 + TLS 证书 + RDAP 域名信息 + 可选威胁情报
- 使用 UCI PhiUSIIL 数据集（2,000 条去重 URL）训练，公开评估指标
- SSRF 防护：阻止私网/元数据 IP、固定解析 IP 防 DNS rebinding、仅 TLS 握手
- 提供 PDF 报告、CSV 历史导出与 /api/v1 分析接口

## 适用场景

- 扫描可疑链接查看钓鱼风险与解释
- 检查网站的 HTTPS/TLS 证书状态
- 通过 API 批量分析 URL 风险
- 查看数据集与模型对比了解检测方法

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L9: PhishGuard is a hybrid machine learning and rule-based cybersecurity analysis platform built with Django and scikit-
> L12: - **Try Live Demo (No Registration):** Instant URL scanner with controlled test fixtures (`http://http.badssl.com/`

## 星数曲线

```mermaid
xychart-beta
    title "Akshay-M-Gupta/PhishGuard-Smart-phishing-link-detection-and-risk-awareness. 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `b7d990a4472c` · [字段定义](../../DATASET.md)*
