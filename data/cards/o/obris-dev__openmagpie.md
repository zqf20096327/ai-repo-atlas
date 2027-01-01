# obris-dev/openmagpie

⭐ 137 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/obris-dev/openmagpie) · [官网](https://www.openmagpie.ai) · 组织维护

**开源自托管社媒监听：LLM 过滤帖子并推送匹配**

自托管社交监听服务器，聚合 Reddit、Hacker News、RSS/Atom、X/Twitter、YouTube、Product Hunt 等来源为 Feed，用户用自然语言描述相关标准，由自选 LLM（本地或 OpenAI 兼容 API）对新帖打分，匹配项经 semantic_filter 门控的 action chain 投递到 webhook、OpenBower 或日志，每步执行留有审计记录。一条脚本命令部署为 Docker 服务，附带 magpie CLI、REST API 与遥测开关。适合需要盯社区讨论的产品与社区运营者。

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

- 自然语言相关标准 + LLM 对新帖语义打分过滤
- 支持本地（Ollama/vLLM/LM Studio/llama.cpp）或托管 OpenAI 兼容后端
- action chain 投递：webhook、OpenBower、日志，支持 instant/digest 模式
- 每步执行与投递均留审计记录，可查 Activity 页

## 适用场景

- 监控社区里关于自己产品的问题与抱怨并及时回应
- 用本地模型在自有基础设施上过滤敏感讨论
- 把匹配帖自动推送到 webhook 接入自有工作流

## 场景标签

 · 领域:社媒监控/信息聚合

## 证据(README 行号)

> L20: You curate sources into a feed, write a natural-language description of what's relevant (for example, "someone frus
> L24: Social listening tools are almost all closed SaaS, behind a paid plan, a trial, or a sales demo. OpenMagpie is open

## 星数曲线

```mermaid
xychart-beta
    title "obris-dev/openmagpie 星数(近 17 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 115 --> 139
    line [117, 118, 119, 120, 122, 126, 127, 128, 129, 130, 132, 133, 134, 135, 136, 137, 137]
```

2026-12-03 117 → 2027-01-01 137（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `2c8422ca222c` · [字段定义](../../DATASET.md)*
