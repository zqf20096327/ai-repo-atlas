# ChengTang1205/signal-brief

⭐ 8 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/ChengTang1205/signal-brief) · [官网](https://signal-brief-e8i.pages.dev/) · 个人维护 · 中文 README

**给个人读者的零服务器双语 AI 财经科技早报与行情终端**

基于 GitHub Actions + Cloudflare Pages/Workers/D1/KV 的 Serverless 终端：每 30 分钟从 116 个中英文源抓取新闻，经本地语义与实体聚类做跨语种去重，生成结构化「核心影响｜多源视角」双栏；提供 45 标的实时行情、8 周期走势与技术指标、自选持仓 AI 简报、edge-tts 合成的双人播客 MP3，并以 7 个只读工具的公开 Remote MCP 接入 Claude/Cursor 等助手。DeepSeek API 可选启用精译，不配也可零成本运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 116 源 × 13 板块聚合，本地语义聚类跨语种去重
- 45 核心标的 60 秒行情 + Compare Mode 归一化对比与 MA/RSI/MACD 技术面
- 自选持仓一键生成 3 段式 AI 盘前/盘后简报
- 7 个只读工具的公开 Remote MCP，免 Key 直连

## 适用场景

- 每天 3 分钟晨读全球 AI 与财经要闻
- 中英文搜索任意美/港/A 股并查看技术指标
- 把自选持仓行情与快讯合成个人早报
- 让 Claude/Cursor 通过 MCP 直接查询新闻与行情

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L42: **信号早报（Signal Brief）**用纯 Serverless 架构（GitHub Actions + Cloudflare Pages / 4 个 Workers / D1 / KV / Workers AI）彻底零服务
> L52: |**全球任意股票搜索 + 自选 AI 简报**|在行情卡片内直接中英文搜索全球任意美/港/A 股、ETF、指数或加密资产（支持 6 位 A 股与 4 位港股代码自动补全），一键收入 **「自选」** 并 60 秒自动刷新；提供 

## 星数曲线

```mermaid
xychart-beta
    title "ChengTang1205/signal-brief 星数(近 3 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-16"]
    y-axis "stars" 3 --> 9
    line [4, 7, 8]
```

2026-12-13 4 → 2026-12-16 8（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 low · 依据 README sha `37b7a939f2ac` · [字段定义](../../DATASET.md)*
