# BraaMohammed/bricks

⭐ 99 · TypeScript · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/BraaMohammed/bricks) · [官网](https://usebricks.xyz) · 个人维护

**本地自托管的开源线索数据增强与冷邮件自动化表格工具**

Bricks 是一个本地运行的销售线索数据增强与外联自动化工具：以表格为界面，每列可配置 AI 提示词、自主网络搜索 agent、Puppeteer 浏览器脚本、JavaScript 公式或 Provider Mode 数据查询，用于公司信息调研、邮箱查找验证与个性化邮件撰写。后端提供 OpenAI 兼容网关，按级联顺序调用 6 家免费额度的推理服务，也可接入 Ollama 本地模型。需要 Node.js 18+ 与 npm，后端本地运行，前端已部署或可自托管；数据全程不离开本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自主网络搜索 agent：按列指令检索并回填答案
- 双 agent 邮件写作循环（writer 与 prospect 互相审改）
- OpenAI 兼容级联网关串接 6 家免费推理服务并自动故障转移
- 内置 Puppeteer 隐身浏览器池与邮箱验证瀑布（Hunter/MillionVerifier/QuickEmailVerification）

## 适用场景

- 上传 CSV 批量补充公司融资、联系人等信息
- 查找并验证潜在客户的可送达邮箱
- 针对每个线索生成并通过角色扮演压力测试的冷邮件
- 用本地模型零成本运行 AI 数据增强列

## 场景标签

`浏览器自动化` `数据分析` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L3: > Bricks is the open-source Clay.com alternative for lead enrichment, cold email and outreach automation, running en
> L9: Bricks runs the same workflows — web scraping, AI agents, browser automation, data synthesis — entirely on your own 
> L60: The backend ships an OpenAI-compatible gateway at `/api/ai/v1` that waterfalls every chat completion across 6 free-

## 星数曲线

```mermaid
xychart-beta
    title "BraaMohammed/bricks 星数(近 18 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-24"]
    y-axis "stars" 72 --> 101
    line [74, 75, 76, 80, 82, 85, 89, 90, 92, 93, 95, 96, 97, 96, 97, 98, 99, 99]
```

2026-11-25 74 → 2026-12-24 99（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d118bb0117d5` · [字段定义](../../DATASET.md)*
