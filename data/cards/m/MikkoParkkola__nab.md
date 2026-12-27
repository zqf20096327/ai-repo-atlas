# MikkoParkkola/nab

⭐ 20 · Rust · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/MikkoParkkola/nab) · [官网](https://mikkoparkkola.github.io/nab/) · 个人维护

**给 LLM/Agent 用的本地 URL 抓取与音视频转写工具**

单一 Rust 二进制，提供三类能力：将任意 URL 抓取为精简 markdown（含浏览器 cookie 注入、1Password 自动登录、指纹伪装）、本地多语言 ASR 转写与说话人分离（Parakeet TDT v3/Qwen3-ASR/whisper 等可选后端）、URL 变更监视推送。默认无云端、无 API key，输出按 LLM 上下文窗口裁剪，默认开启提示注入检测与 YARA-X 签名脱敏。以 CLI、MCP 服务器（12 工具）与 Claude Code 插件三种形态提供。安全防护模块为 Enterprise Edition，商业使用需商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任意 URL 转为 token 精简的 markdown，支持查询聚焦抽取与 token 预算
- 设备端多语言 ASR + 说话人分离（25 种欧洲语言，可选 Qwen3-ASR 处理 zh/ja/ko/vi）
- 默认开启的提示注入防护（Secure Ingestion + YARA-X 签名）
- URL 变更监视：条件 GET、变更检测、自适应退避，经 MCP resources 订阅

## 适用场景

- 让 Agent/Claude Code 读取网页、文档、RSS 而不塞满上下文窗口
- 本地转写带多人对话的音视频并标注说话人
- 订阅页面变化并在内容更新时收到推送
- 带登录态抓取内部看板或需付费墙的资料

## 场景标签

`语音识别` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L14: Give nab a URL and it gives back the content as structured text that an LLM can easily read: web pages, documents, 
> L20: nab is a single Rust binary that does three things very well: it **fetches** any URL as clean markdown (with your r
> L60: |`nab-mcp`|MCP 2025-11-25 and 2026-07-28 server. stdio + Streamable HTTP. 12 tools, 4 prompts, 2+N resources, struc

## 星数曲线

```mermaid
xychart-beta
    title "MikkoParkkola/nab 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-06", "2026-12-27"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-28 19 → 2026-12-27 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `06e075b8d346` · [字段定义](../../DATASET.md)*
