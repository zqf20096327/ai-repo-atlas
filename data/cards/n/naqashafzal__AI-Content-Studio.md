# naqashafzal/AI-Content-Studio

⭐ 1,096 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/naqashafzal/AI-Content-Studio) · [官网](http://ai.nullpk.com) · 个人维护

**给内容创作者：本地自托管的脚本、配音、视频自动生成与上传工具**

自托管的开源 AI 视频内容生产工具，覆盖趋势发现（Google News RSS/Wikipedia/HackerNews 抓取并附来源）、脚本撰写、多语言配音（Edge-TTS 等）、剪辑合成（FFmpeg GPU 编码）与 YouTube OAuth 上传。架构为 Next.js 前端（:3000）+ FastAPI/SQLite 后端（:8008），内部由 Strategy/Trend/Research/CreativeDirector/QA 等 7 个 Agent 编排 6 阶段生产流程，QA 分数低于 80 触发自动重写。含 24h SQLite 响应缓存与硬性美元 API 预算上限，本地优先模式下经 Ollama 免费运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 个专职 Agent 组成的多智能体编排与 QA 自愈重写循环
- FrugalGPT 路由：Ollama 本地优先 + 24h 缓存 + USD 预算硬上限
- 5 人格合成观众留存模拟与一键脚本修复
- 长视频到 10 种渠道内容的一键改写与 YouTube OAuth 上传

## 适用场景

- 本地自动产出带配音与字幕的 YouTube 视频
- 把长视频剪成 9:16 竖版短视频并生成字幕
- 为视频批量生成标题、缩略图文案与多平台帖子

## 场景标签

`多智能体` `AI 写作` `语音合成` `视频生成` · 领域:Agent 开发

## 证据(README 行号)

> L73: 2. **Supervisory Multi-Agent Direction** — Specialized AI agents (`StrategyAgent`, `TrendDiscoveryAgent`, `Research
> L75: 4. **FrugalGPT Local-First & Zero-Waste Credit Guard** — Runs locally via **Ollama**, **Edge-TTS**, **Whisper / fas
> L116: AI Content Studio is a **2-tier local full-stack engine**: a responsive **Next.js 16 (Turbopack)** web interface o

## 星数曲线

```mermaid
xychart-beta
    title "naqashafzal/AI-Content-Studio 星数(近 25 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 981 --> 1106
    line [991, 995, 999, 1000, 1003, 1014, 1019, 1024, 1029, 1032, 1040, 1043, 1050, 1055, 1061, 1064, 1068, 1071, 1072, 1076, 1085, 1089, 1094, 1096, 1096]
```

2026-11-30 991 → 2026-12-29 1,096（+105）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `da1f05c92fa9` · [字段定义](../../DATASET.md)*
