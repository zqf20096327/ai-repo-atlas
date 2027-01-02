# obris-dev/openmagpie

⭐ 137 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/obris-dev/openmagpie) · [官网](https://www.openmagpie.ai) · 组织维护

**自托管的开源社交监听：用 LLM 过滤平台讨论并推送匹配**

从 Reddit、Hacker News、RSS/Atom、X/Twitter、YouTube、Product Hunt 拉取帖子，用户用自然语言描述关注点，由自选 LLM（本地 Ollama/vLLM/LM Studio 或任意 OpenAI 兼容 API）对每条新帖打分，匹配项经 webhook、Slack、OpenBower 或日志即时或摘要投递。以 Feed+Watch 的动作链组织，每步运行结果可审计。一条命令安装到 Linux 服务器或 Docker Desktop，Apache 2.0，含 ee/ 目录保留为未来商业功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言标准 + 自选 LLM 对新帖语义打分过滤
- 支持 Reddit/HN/RSS/X/YouTube/Product Hunt 等来源
- 动作链：semantic_filter 门槛 + webhook/Slack/OpenBower/日志投递
- 每步运行与 webhook 调用均记录可审计

## 适用场景

- 监控社交媒体上关于我产品的讨论并及时回复
- 用自己本地跑的模型让匹配数据留在自己的基础设施上
- 把匹配的帖子自动推送到 Slack 频道或 webhook

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L20: You curate sources into a feed, write a natural-language description of what's relevant (for example, "someone frus
> L24: Social listening tools are almost all closed SaaS, behind a paid plan, a trial, or a sales demo. OpenMagpie is open

## 星数曲线

```mermaid
xychart-beta
    title "obris-dev/openmagpie 星数(近 16 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 117 --> 138
    line [118, 119, 120, 122, 126, 127, 128, 129, 130, 132, 133, 134, 135, 136, 137, 137]
```

2026-12-04 118 → 2027-01-02 137（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `90e6aa78c9ba` · [字段定义](../../DATASET.md)*
