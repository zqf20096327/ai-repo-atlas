# obris-dev/openmagpie

⭐ 132 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/obris-dev/openmagpie) · [官网](https://www.openmagpie.ai) · 组织维护

**自托管社交聆听工具：本地 LLM 过滤社媒提及推送命中**

自托管的开源社交聆听系统：用户将 X/Twitter、YouTube、Reddit、Hacker News、RSS/Atom、Product Hunt 等来源策展为 Feed，用自然语言描述相关性标准，由任意 OpenAI 兼容端点（默认 Ollama）运行的本地 LLM 对每条新帖打分，命中项经 webhook/OpenBower/日志交付，其余丢弃。以 Feed/Watch/动作链为核心模型，附 magpie CLI 管理认证、监听、回填与投递记录；通过 Docker 与 make 调度持续运行，升级保留数据。UI 尚在开发中，当前以 CLI 和日志为主要交互方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自然语言相关性标准 + 本地 LLM 对新帖语义过滤打分
- 支持 Ollama/vLLM/llama.cpp/LM Studio 等 OpenAI 兼容端点
- Feed/Watch/动作链：semantic_filter 后接 webhook/日志投递，支持即时或摘要批量
- 一键 quickstart 脚本与 make 升级流程，数据卷持久保留

## 适用场景

- 监控 Reddit/HN 上关于自己产品的问题与抱怨并及时回应
- 监听对现有社交监测工具不满、寻求替代品的潜在用户
- 把命中的社区讨论推送到 webhook 接入自有工作流

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L21: You curate sources into a feed, write a natural-language description of what's relevant (for example, "someone frus
> L67: OpenMagpie is BYO LLM; the dev stack doesn't bundle one. Whatever you already run almost certainly works, because *
> L73: Set `ENGINE_MODEL` to the model you want to judge with. A 7B model judges in roughly 1 to 3 seconds on Apple Silico

## 星数曲线

```mermaid
xychart-beta
    title "obris-dev/openmagpie 星数(近 17 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 104 --> 134
    line [106, 107, 108, 110, 111, 113, 117, 118, 119, 120, 122, 126, 127, 128, 129, 130, 132]
```

2026-11-24 106 → 2026-12-23 132（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `81826389c3f4` · [字段定义](../../DATASET.md)*
