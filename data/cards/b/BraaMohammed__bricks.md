# BraaMohammed/bricks

⭐ 99 · TypeScript · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/BraaMohammed/bricks) · [官网](https://usebricks.xyz) · 个人维护

**本地运行的开源线索富化与冷邮件自动化表格工具**

Bricks 是一个本地运行的表格式数据富化工具：每列可配置 AI 提示、网络搜索 agent、Puppeteer 脚本或 JavaScript 公式，覆盖线索富化、邮件查找验证、双 agent 冷邮件撰写与浏览器自动化。后端内置 OpenAI 兼容网关，跨 6 家免费额度推理服务商做瀑布式故障转移；数据留在本机，使用自己的 API key 或 Ollama 本地模型。需 Node.js 18+ 本地运行后端，Chromium 浏览器需修改本地网络访问设置，使用 Ollama 时需配置跨域。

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

- 每列可编程：JavaScript 公式、AI 提示、搜索 agent、Puppeteer 脚本
- Writer/Prospect 双 agent 循环审核冷邮件文案直至通过
- OpenAI 兼容网关跨 6 家免费服务商自动瀑布切换
- 邮件验证瀑布（Hunter→MillionVerifier→QuickEmailVerification）

## 适用场景

- 用 CSV 表格批量查找并验证潜在客户邮箱
- 本地生成经 persona 审核的冷邮件文案
- 在自有机器上抓取并整理公司调研信息

## 场景标签

`浏览器自动化` `AI 写作` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: Bricks runs the same workflows — web scraping, AI agents, browser automation, data synthesis — entirely on your own 
> L13: ### Autonomous Web Research Agent
> L60: The backend ships an OpenAI-compatible gateway at `/api/ai/v1` that waterfalls every chat completion across 6 free-

## 星数曲线

```mermaid
xychart-beta
    title "BraaMohammed/bricks 星数(近 18 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 71 --> 101
    line [73, 74, 75, 76, 80, 82, 85, 89, 90, 92, 93, 95, 96, 97, 96, 97, 98, 99]
```

2026-11-21 73 → 2026-12-20 99（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `0eec4af731fa` · [字段定义](../../DATASET.md)*
