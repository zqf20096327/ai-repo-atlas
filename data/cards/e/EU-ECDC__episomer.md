# EU-ECDC/episomer

⭐ 74 · R · EUPL-1.2 · 推送 2026-11-27 · [GitHub](https://github.com/EU-ECDC/episomer) · 组织维护

**公共卫生机构用社交媒体数据做疫情早期信号检测的 R 包**

由 ECDC 开发的 R 包，基于 epitweetr 目标构建：按主题从 Bluesky/Mastodon API 收集帖文与元数据并存入数据库，进行地理定位与关键词/URL/话题标签抽取，信号检测算法在帖文量超过预期时发送邮件告警。附带六个页面的 Shiny 应用（仪表盘、告警、地理标注、数据保护、配置、故障排查），告警页支持训练机器学习模型做告警分类。提供 Docker 部署与多机拆分方案的文档，主题与关键词可修改以扩展到其他领域。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | EUPL-1.2 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按时间/地点/主题自动监测社交媒体帖文趋势并发邮件告警
- Shiny 应用内可训练机器学习模型对告警分类
- 支持 Docker 与多机部署，可扩展接入新社交媒体源
- 地理定位算法可评估并提供人工标注改进

## 适用场景

- 传染病公共卫生威胁的早期信号检测
- 流行病智能流程中的信号过滤、验证与初步评估
- 按数据删除请求检索、匿名化并删除存储帖文

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L7: `{episomer}` has been created by building on `{epitweetr}` objectives and functionalities. The `{episomer}` package 
> L9: The general principle behind `{episomer}` is that it collects posts and related metadata from social media APIs acco
> L15: - alerts page : view the current alerts and train machine learning models for alert classification on user defined 

## 星数曲线

```mermaid
xychart-beta
    title "EU-ECDC/episomer 星数(近 4 点)"
    x-axis ["2026-11-13", "2026-11-18", "2026-12-10", "2026-12-12"]
    y-axis "stars" 71 --> 75
    line [72, 73, 74, 74]
```

2026-11-13 72 → 2026-12-12 74（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `1054e1681ec1` · [字段定义](../../DATASET.md)*
