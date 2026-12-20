# MikkoParkkola/nab

⭐ 20 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/MikkoParkkola/nab) · [官网](https://crates.io/crates/nab) · 个人维护

**面向 LLM agent 的本地网页抓取/ASR/URL 监控 CLI 与 MCP 服务器**

单个 Rust 二进制，提供三块能力：将任意 URL 抓取为干净 markdown（带真实浏览器 Cookie、1Password 自动登录、passkey、反爬绕过、默认开启的提示注入防护）；本地多语言语音转写与说话人分离（Parakeet TDT v3、可选 Qwen3-ASR）及 Apple Vision OCR；通过 MCP resources 订阅 URL 变更并推送通知。以 CLI、MCP 服务器和 Claude Code 插件形式分发，默认无 API key、全部本地运行，输出按 LLM 上下文窗口整形。两个防护模块为企业版权限（非商业免费）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- fetch 输出干净 markdown，支持 BM25-lite 聚焦抽取与 token 预算
- 本地 ASR/说话人分离/OCR，无需云端与 API key
- 默认开启 Secure Ingestion 与 YARA-X 提示注入防护
- 通过 MCP resources 监控任意 URL 变更（条件 GET、语义 diff）

## 适用场景

- 让 Claude Code/Cursor 等 agent 抓取需要登录或反爬的网页
- 本地转写带说话人区分的音视频文件
- 订阅网页/RSS 式内容变更并接收通知
- 防止抓取页面中的隐藏提示注入进入模型上下文

## 场景标签

`网页抓取` `语音识别` `OCR` · 领域:效率与自动化

## 证据(README 行号)

> L18: nab is a single Rust binary that does three things very well: it **fetches** any URL as clean markdown (with your r
> L58: |`nab-mcp`|MCP 2025-11-25 and 2026-07-28 server. stdio + Streamable HTTP. 12 tools, 4 prompts, 2+N resources, struc
> L22: - **Token-lean by design.** nab returns only what an LLM actually needs — clean markdown, BM25-lite query-focused e

## 星数曲线

```mermaid
xychart-beta
    title "MikkoParkkola/nab 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-12-06", "2026-12-20"]
    y-axis "stars" 17 --> 21
    line [18, 19, 20, 20]
```

2026-11-21 18 → 2026-12-20 20（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d2734c020081` · [字段定义](../../DATASET.md)*
