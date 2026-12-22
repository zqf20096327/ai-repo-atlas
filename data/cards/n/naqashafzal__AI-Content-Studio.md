# naqashafzal/AI-Content-Studio

⭐ 1,071 · Python · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/naqashafzal/AI-Content-Studio) · [官网](http://ai.nullpk.com) · 个人维护

**给内容创作者的本地 AI 视频自动生产工具：从脚本到上传全自动**

自托管的本地优先 AI 视频制作平台：Next.js 前端加 FastAPI 后端，覆盖趋势发现（Google News RSS/HackerNews/Wikipedia 引用源）、多 agent 脚本规划与 QA 自愈、Edge-TTS 配音、OpenCV 风格克隆、9:16 短片剪辑与字幕、EBU R128 音频母带、GPU FFmpeg 渲染，以及 YouTube OAuth 自动上传。模型调用经 FrugalGPT 网关：先查 24h SQLite 缓存，本地 Ollama 优先，超出 USD 预算上限才升级到云端 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 阶段自动生产流程：趋势发现→脚本→QA 自愈→渲染→打包→发布
- FrugalGPT 路由：24h SQLite 缓存、本地 Ollama 优先、USD 预算硬上限
- 15 个工作台覆盖剪辑、配音（8 语言）、缩略图、多平台文案再利用
- 发布后 views/CTR/留存指标回流学习，注入后续创作

## 适用场景

- 自动生成 YouTube 长视频与 Shorts 并自动上传
- 把长视频一键剪成 9:16 竖版短片并加逐词字幕
- 为一条脚本批量产出多平台文案与多语言配音版本

## 场景标签

`视频生成` `AI 写作` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L116: AI Content Studio is a **2-tier local full-stack engine**: a responsive **Next.js 16 (Turbopack)** web interface o
> L129: 4. **FrugalGPT Model Routing (`model_gateway.py`):** Every LLM call checks the **24h SQLite Response Cache** first

## 星数曲线

```mermaid
xychart-beta
    title "naqashafzal/AI-Content-Studio 星数(近 25 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 949 --> 1082
    line [960, 964, 970, 976, 983, 988, 991, 995, 999, 1000, 1003, 1014, 1019, 1024, 1029, 1032, 1040, 1043, 1050, 1055, 1061, 1064, 1068, 1071, 1071]
```

2026-11-23 960 → 2026-12-22 1,071（+111）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `ed3b3d9eed0e` · [字段定义](../../DATASET.md)*
