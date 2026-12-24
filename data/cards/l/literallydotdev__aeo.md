# literallydotdev/aeo

⭐ 26 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/literallydotdev/aeo) · [官网](https://www.literally.dev) · 组织维护

**本地运行 AI 可见性（AEO）审计的 CLI：测量 AI 助手是否提及并引用你**

面向企业与开发者的 AEO 审计工具：向 ChatGPT、Claude、Gemini、Perplexity 与 Google AI Overviews 提出买家会问的问题，测量答案中是否提及、引用本品牌及推荐了谁，并生成可离线验证的证据包与报告。在用户自己的机器上用自备的 provider key 运行，无遥测与上传；用 Vercel AI Gateway 与 DataForSEO 提供答案与搜索数据；每次运行需先批准费用上限，报告中的比率附 Wilson 置信区间。支持自定义国家/语言、提问深度、自定义模型面与消费级产品抓取面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 4 个 API 聊天面、Google AI Overviews、消费级应用与编码 agent 等测量面
- 本地运行、自备 key、无遥测，输出可离线验证的证据包
- 运行前费用估算与 --max-usd 上限，超限前可恢复停止
- 比率附带计数与 Wilson 95% 置信区间，支持自定义国家/语言与探测深度

## 适用场景

- 测量我的品牌在 AI 助手回答中被提及和引用的比例
- 追踪竞争对手在 AI 推荐中的份额变化
- 按不同国家与语言市场对比 AI 可见性

## 场景标签

 · 领域:营销/搜索可见性分析

## 证据(README 行号)

> L3: Measure how AI assistants answer the questions your buyers ask: whether they
> L5: the audit on your own machine with your own provider keys, and writes a
> L103: Each API chat surface (`chatgpt`, `claude`, `gemini`, `perplexity`) asks a

## 星数曲线

```mermaid
xychart-beta
    title "literallydotdev/aeo 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-13", "2026-12-15", "2026-12-19", "2026-12-24"]
    y-axis "stars" 13 --> 27
    line [14, 15, 18, 22, 23, 24, 25, 26, 26]
```

2026-11-25 14 → 2026-12-24 26（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d9a93ed11942` · [字段定义](../../DATASET.md)*
