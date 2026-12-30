# stkzlv/ContentEngineAI

⭐ 13 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/stkzlv/ContentEngineAI) · 个人维护

**把商品或话题批量生成为竖屏短视频并定时发布到社交平台**

内容引擎流水线：抓取 Amazon 商品数据或读取话题清单，用 AI 生成脚本、配音（Google Chirp 3 HD / Gemini TTS）与字幕，渲染 9:16 竖屏视频，并通过 API 定时发布到 YouTube、TikTok、Instagram，发布后自动清理与记录已发布商品。支持批量处理、平台化元数据生成、联盟链接挂载与合规声明配置。以源码检出方式运行（Python 3.12 + Poetry + FFmpeg），明确不发布为 PyPI 包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 从抓取到发布的端到端自动化，含定时发布槽位与发布后清理
- AI 生成脚本、配音与内容感知字幕（可选 pycaps 动画字幕引擎）
- 批量处理数百商品，输出 JSON/CSV 已发布商品登记表
- 链接挂载（Lnk.Bio）与 FTC/联盟披露文案的可选配置

## 适用场景

- 批量生成 Amazon 商品的测评短视频并定时发布
- 按话题清单批量产出教程类短视频
- 联盟营销内容自动附带披露与主页链接

## 场景标签

`视频生成` `工作流自动化` `网页抓取` `语音合成` · 领域:效率与自动化

## 证据(README 行号)

> L10: **ContentEngineAI** is an AI-powered pipeline that turns a product listing or a topic into a short, vertical (9:16)
> L26: ContentEngineAI runs from a checkout, not from a PyPI install: `poetry install`
> L31: # 1. Setup (requires Python 3.12+, FFmpeg, Poetry)

## 星数曲线

```mermaid
xychart-beta
    title "stkzlv/ContentEngineAI 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-09", "2026-12-30"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-01 12 → 2026-12-30 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `0db3621537dd` · [字段定义](../../DATASET.md)*
