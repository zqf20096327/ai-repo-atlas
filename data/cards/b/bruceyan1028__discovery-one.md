# bruceyan1028/discovery-one

⭐ 44 · Python · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/bruceyan1028/discovery-one) · [官网](https://bruceyan1028.github.io/discovery-one/) · 个人维护 · 中文 README

**面向 AI 从业者的多平台资讯聚合与情报工作台**

将 X、GitHub、arXiv、Hacker News、科技媒体、技术博客、视频与播客等公开信源统一采集、去重、归类，按频道与实体组织，自动生成日报与周报，并提供模型、开源项目、融资与产品数据看板。AI 部分用于内容分类、相关性判断与重要性评分，模型服务可选，未配置时退回本地规则流程。支持飞书/Webhook/邮件推送，提供 REST API 与只读 MCP 工具接入 AI 助手。以 Python/FastAPI + React 技术栈自托管部署，管理接口使用 Bearer token 访问控制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聚合 RSS/JSON API/列表页/X/YouTube 等多类公开信源并去重
- AI 筛选评分可选，未配置模型时使用本地规则流程
- 日报周报定时生成，支持飞书卡片、Webhook、SMTP 推送
- 提供 REST API 与只读 stdio MCP 工具接入 AI 助手

## 适用场景

- 跟踪 AI 领域论文、开源项目与社区动态的日常更新
- 产品/战略/投资团队观察模型、公司与资本动向
- 把行业简报推送到飞书群或自有工作流
- 通过 MCP 让 AI 助手查询已采集的资讯与简报

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L43: |**AI 筛选与评分**|对内容做分类、相关性判断和重要性评分；模型服务可选，未配置时仍可使用本地规则流程。|
> L196: 模型配置使用兼容 OpenAI 的接口，也可在工作台设置页保存。未配置模型时，系统使用本地规则与演示评分，可体验完整流程；这些分数不代表模型评估结果。

## 星数曲线

```mermaid
xychart-beta
    title "bruceyan1028/discovery-one 星数(近 5 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 0 --> 48
    line [4, 16, 30, 35, 44]
```

2026-12-10 4 → 2026-12-15 44（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `4ad440354355` · [字段定义](../../DATASET.md)*
