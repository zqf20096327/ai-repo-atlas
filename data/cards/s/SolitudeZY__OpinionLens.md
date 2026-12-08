# SolitudeZY/OpinionLens

⭐ 54 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/SolitudeZY/OpinionLens) · 个人维护 · 中文 README

**给个人研究者的社媒舆情采集与 AI 报告 Windows 桌面工具**

基于 Electron + FastAPI sidecar 的 Windows 桌面舆情工具，通过运行时 patch 集成 MediaCrawler 采集引擎（不改上游源码），覆盖 7 个社媒平台的关键词内容与评论采集，提供扫码登录、多账号号池、断点续采、Excel 导出与本地 SQLite 落库。AI 报告由用户配置的模型 API（OpenAI 兼容/DeepSeek/Anthropic）生成叙述，本地渲染 HTML；AI 未配置或失败时回退本地模板。数据本地保存，不上传云端。仅支持 Windows 10/11，依赖 Node.js、uv 与系统 Edge/Chrome。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 个社媒平台的扫码登录、关键词采集与断点续采
- 多账号号池：独立 Chromium profile、健康度与选号策略、失败自动切号
- 模型 API 生成 AI 舆情报告，本地渲染并可自然语言指令修订版本
- 采集完成/报告生成等事件的通知推送（邮件/企微/Bark/Webhook）

## 适用场景

- 按关键词采集多个社媒平台的内容与评论并导出 Excel
- 定期生成某话题的舆情分析报告并保留历史版本
- 维护多个社媒账号池做长时间采集任务
- 在本机完成数据采集、存储与分析，数据不出本机

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L19: **舆见 OpinionLens** 是一款面向个人研究者、品牌运营与中小团队的 Windows 桌面舆情工具：
> L55: |AI 叙述 + 本地渲染|数据包交给用户配置的模型 API 生成叙述，桌面端本地渲染 HTML 报告并落盘|
> L84: |多 LLM 模型 API|在应用内配置 **OpenAI 兼容（含 DeepSeek/Ollama/vLLM/中转站）、DeepSeek、Anthropic** 等模型 API，用于 AI 报告叙述；可多套配置、指定默认、测试连

## 星数曲线

```mermaid
xychart-beta
    title "SolitudeZY/OpinionLens 星数(近 12 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 10 --> 58
    line [14, 29, 37, 38, 41, 42, 50, 51, 52, 53, 54, 54]
```

2026-11-20 14 → 2026-12-08 54（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `e9a2fb71e782` · [字段定义](../../DATASET.md)*
