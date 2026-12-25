# obris-dev/openmagpie

⭐ 133 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/obris-dev/openmagpie) · [官网](https://www.openmagpie.ai) · 组织维护

**自托管社交媒体监听工具：本地 LLM 过滤与你相关的帖子**

自托管的开源社交监听系统：将 X/Twitter、YouTube、Reddit、Hacker News、RSS/Atom、Product Hunt 等来源策展为 feed，用户用自然语言描述关注标准，由任意 OpenAI 兼容端点（Ollama、vLLM、LM Studio 等，自带 LLM）对每条新帖打分，匹配项经 webhook 或日志输出。安装脚本拉取 Docker 镜像部署，配 magpie CLI 与 magpie-admin 管理工具，提供开发 quickstart、后台调度与升级备份机制。UI 尚在开发中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自然语言标准 + 本地 LLM 对帖子打分过滤
- 支持 X/Twitter、YouTube、Reddit、Hacker News、RSS/Atom、Product Hunt 等来源
- BYO LLM：任意 OpenAI 兼容 /v1 端点（本地或托管）
- 一条命令安装脚本部署 Docker 镜像，含 magpie CLI 与升级/备份/密钥轮换

## 适用场景

- 监控社交平台上关于自己产品的讨论与求助帖
- 订阅大量 RSS/Reddit 来源只读 LLM 筛出的匹配项
- 在 Linux 服务器或 Docker Desktop 上自托管监听管道

## 场景标签

 · 领域:舆情/社交监听

## 证据(README 行号)

> L19: You scan social platforms and community sites (X/Twitter, YouTube, Reddit, Hacker News, RSS feeds, and more) lookin
> L21: You curate sources into a feed, write a natural-language description of what's relevant (for example, "someone frus
> L86: OpenMagpie is BYO LLM; the dev stack doesn't bundle one. Whatever you already run almost certainly works, because *

## 星数曲线

```mermaid
xychart-beta
    title "obris-dev/openmagpie 星数(近 17 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25"]
    y-axis "stars" 105 --> 135
    line [107, 108, 110, 111, 113, 117, 118, 119, 120, 122, 126, 127, 128, 129, 130, 132, 133]
```

2026-11-26 107 → 2026-12-25 133（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `9fe9a822bde9` · [字段定义](../../DATASET.md)*
