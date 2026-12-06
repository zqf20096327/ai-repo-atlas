# obris-dev/openmagpie

⭐ 119 · Python · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/obris-dev/openmagpie) · [官网](https://www.openmagpie.ai) · 组织维护

**开源自托管社交监听：本地 LLM 筛选社媒提及**

自托管的社会化监听工具：将 X/Twitter、YouTube、Reddit、Hacker News、RSS/Atom、Product Hunt 等来源策展为 Feed，用自然语言描述相关性标准，由任意 OpenAI 兼容端点（本地或托管）的 LLM 对每条新帖评分，命中的内容经 webhook、OpenBower 信号或日志交付。提供 magpie CLI 管理 feed、watch、token 与交付记录，后台调度分四阶段运行，升级时保留数据库数据。UI 尚在开发中，当前结果输出到终端与日志。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言相关性描述 + LLM 语义过滤评分，替代人工刷帖
- BYO LLM：Ollama/vLLM/llama.cpp/LM Studio 等 OpenAI 兼容端点均可接入
- Feed/Watch 抽象与 action chain（semantic_filter→webhook/bower/log），支持即时与摘要两种交付
- curl 一键 quickstart，Docker + uv 运行，Apache 2.0 全栈开源

## 适用场景

- 监控社媒上关于自己产品的提及并及时回应
- 发现正在遭遇我的产品所解决问题的潜在用户提问
- 自托管替代闭源 SaaS 社交监听工具，用自己的模型控制成本

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L21: You curate sources into a feed, write a natural-language description of what's relevant (for example, "someone frus
> L67: OpenMagpie is BYO LLM; the dev stack doesn't bundle one. Whatever you already run almost certainly works, because *
> L186: Social listening is a crowded market (Brand24, Mention, Octolens, Syften, and tools like OutX that pair monitoring

## 星数曲线

```mermaid
xychart-beta
    title "obris-dev/openmagpie 星数(近 18 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 69 --> 123
    line [73, 86, 94, 98, 100, 102, 103, 104, 106, 107, 108, 110, 111, 113, 117, 118, 119, 119]
```

2026-11-06 73 → 2026-12-06 119（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `6848c1514ffe` · [字段定义](../../DATASET.md)*
