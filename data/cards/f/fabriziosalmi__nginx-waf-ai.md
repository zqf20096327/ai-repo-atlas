# fabriziosalmi/nginx-waf-ai

⭐ 13 · HTML · MIT · 推送 2026-12-29 · [GitHub](https://github.com/fabriziosalmi/nginx-waf-ai) · 个人维护

**用机器学习检测 HTTP 威胁并为 nginx 自动生成部署 WAF 规则**

面向 nginx 运维团队的 Web 应用防火墙自动化系统：采集 nginx 节点 HTTP 流量并提取安全特征（URL 模式、SQL 注入/XSS 标志等），用 scikit-learn 的 Isolation Forest 做未知威胁异常检测、Random Forest 做已知攻击分类，将预测转换为 nginx deny/allow 规则，并通过 SSH 部署到多节点（失败时配置回滚）。以 FastAPI REST API（JWT+RBAC）、网页控制面板与 CLI 提供，Docker Compose 一键起含 Prometheus/Grafana/Loki 的全栈。README 明确声明项目处于早期阶段，部分 API 端点未实现或被注释。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Isolation Forest（未知威胁）+ Random Forest（SQL 注入/XSS/暴力破解分类）双模型检测
- ML 预测自动转换为 nginx 规则并经 SSH 多节点部署、失败回滚
- FastAPI + JWT/RBAC 的 REST API、网页控制面板与 CLI 三种操作方式
- Prometheus 指标端点及可选 Grafana/Loki 监控栈

## 适用场景

- 为多台 nginx 节点自动化生成和下发封禁规则
- 从访问日志中检测 SQL 注入、XSS、暴力破解等攻击
- 搭建带 Prometheus/Grafana 的 WAF 监控体系

## 场景标签

`网络安全` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: Nginx WAF AI analyzes HTTP traffic patterns, detects threats using machine learning, and generates protective WAF r
> L21: - **ML-based Threat Detection** - Uses scikit-learn Isolation Forest (anomaly detection) and Random Forest (classif
> L22: - **WAF Rule Generation** - Converts ML predictions into nginx `deny`/`allow` rules

## 星数曲线

```mermaid
xychart-beta
    title "fabriziosalmi/nginx-waf-ai 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-25", "2027-01-01"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-02 12 → 2027-01-01 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `20c4a48eb38f` · [字段定义](../../DATASET.md)*
