# Zagato27/LoadLens

⭐ 16 · Python · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/Zagato27/LoadLens) · 个人维护

**从已有指标生成负载测试报告的 Web 应用，带经数据核验的 AI 分析**

读取 Prometheus、VictoriaMetrics、InfluxDB（直接或经 Grafana）中负载测试窗口的指标，存入 TimescaleDB 后构建报告：负载台阶检测、SLA 判定（pass/risk/fail/no_data，规则驱动、不涉及模型）、按领域的 AI 分析、运行对比与基于 Universal Scalability Law 的容量预测。AI 分析的每个数字先与采集数据核对再入报告，多个候选答案由 judge 评分挑选。支持通过 SSH/Docker/Kubernetes/GitLab CI/Jenkins 启动 k6、JMeter、Locust、Gatling，并发布报告到 Confluence。提供 Docker demo（内置 LLM 与 Prometheus stub）和生产部署配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性台阶检测与 SLA 判定，判定过程不涉及模型
- AI 分析逐数字核验：发现中的数值先与采集数据比对
- 支持 Perplexity、OpenAI 兼容 API、Anthropic、GigaChat (mTLS) 四类 LLM 提供方
- 43 个查询包覆盖 JVM、Kafka、PostgreSQL、Redis 等指标域

## 适用场景

- 把 k6/JMeter/Gatling/Locust 的指标汇总成一份带 SLA 判定的报告
- 上线前对比两次压测运行并预测目标负载所需实例数
- 把测试报告和发布趋势自动发布到 Confluence

## 场景标签

 · 领域:性能测试/可观测性

## 证据(README 行号)

> L21: - **Deterministic steps and SLA verdicts.** A step detector finds the plateaus, the stable maximum and the moment t
> L22: - **AI analysis per domain, every number checked.** Each domain gets its own analysis; several candidates are score
> L76: 4. **AI analysis.** Each domain gets a prompt with its data, the test profile and a structured description of the s

## 星数曲线

```mermaid
xychart-beta
    title "Zagato27/LoadLens 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-13", "2027-01-01"]
    y-axis "stars" 13 --> 17
    line [14, 15, 16, 16]
```

2026-12-03 14 → 2027-01-01 16（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `c6bce1304659` · [字段定义](../../DATASET.md)*
