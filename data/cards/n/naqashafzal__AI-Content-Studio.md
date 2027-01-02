# naqashafzal/AI-Content-Studio

⭐ 1,106 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/naqashafzal/AI-Content-Studio) · [官网](https://nullpk.com/c/ai-content-studio) · 个人维护

**自托管 AI 视频内容自动化工具：脚本、配音、视频生成与自动上传**

本地优先的 AI 内容生产工具，采用 Next.js 前端 + FastAPI 后端的两层架构，通过 7 个专职 agent 组成的监督式多代理流程完成趋势发现、带来源引用的资料研究、分镜脚本生成、QA 自检重写、配音与渲染打包，最终支持 OAuth 认证的 YouTube 自动上传。渲染链路依赖 FFmpeg（支持 GPU 编码器自动检测），语音使用 Edge-TTS 等本地引擎，LLM 调用按本地 Ollama 优先路由，配合 SQLite 24 小时响应缓存与美元预算上限控制 API 支出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 个专职 agent 的多代理生产流水线，含 QA 自愈重写（低于 80/100 分触发）
- 本地优先 LLM 路由：Ollama 优先 + SQLite 24h 缓存 + USD 预算硬上限
- Edge-TTS 多语言配音（含乌尔都语语音优化）与 GPU 编码自动检测
- 基于 Google News RSS / Wikipedia / HackerNews 的带来源引用事实研究

## 适用场景

- 无人出镜 YouTube 频道的脚本到成片自动化生产
- 长视频一键切出 9:16 竖版短视频并生成逐词字幕
- 已有视频多平台分发内容的批量再加工
- 本地运行降低 API 成本的内容生产流程

## 场景标签

`视频生成` `语音合成` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L73: 2. **Supervisory Multi-Agent Direction** — Specialized AI agents (`StrategyAgent`, `TrendDiscoveryAgent`, `Research
> L116: AI Content Studio is a **2-tier local full-stack engine**: a responsive **Next.js 16 (Turbopack)** web interface o
> L129: 4. **FrugalGPT Model Routing (`model_gateway.py`):** Every LLM call checks the **24h SQLite Response Cache** first

## 星数曲线

```mermaid
xychart-beta
    title "naqashafzal/AI-Content-Studio 星数(近 26 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 989 --> 1116
    line [999, 1000, 1003, 1014, 1019, 1024, 1029, 1032, 1040, 1043, 1050, 1055, 1061, 1064, 1068, 1071, 1072, 1076, 1085, 1089, 1094, 1096, 1104, 1103, 1106, 1106]
```

2026-12-04 999 → 2027-01-02 1,106（+107）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `3ef353dfcc18` · [字段定义](../../DATASET.md)*
