# MikkoParkkola/nab

⭐ 20 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/MikkoParkkola/nab) · [官网](https://crates.io/crates/nab) · 个人维护

**给 LLM agent 用的网页抓取/音频转写 CLI 与 MCP server**

单个 Rust 二进制，提供三类能力：将任意 URL 抓取为面向 token 预算的干净 markdown（带浏览器 cookie、1Password/WebAuthn 登录、反爬绕过）、本地多语言 ASR 与说话人分离（Parakeet TDT v3/Qwen3-ASR/sherpa-onnx/whisper 可选后端）及 Apple Vision OCR、以及 URL 变更订阅推送。默认无 API key、全本地运行。默认开启两道提示注入防御 guard（该两模块为 Enterprise Edition，非商业用途免费）。通过 MCP server 接入 Claude Code/Cursor 等 agent 客户端。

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

- nab fetch 将 URL 转为干净 markdown，支持 BM25-lite 聚焦提取与 token 预算
- 本地 ASR/说话人分离与 OCR，无云依赖、默认无 API key
- 默认开启 Secure Ingestion 与 YARA-X 两道提示注入防御（Enterprise Edition 模块）
- 提供 MCP server（stdio + Streamable HTTP）与 Claude Code 插件

## 适用场景

- 让 agent 通过 MCP 抓取网页并控制 token 开销
- 本地转写带多说话人的音视频文件
- 订阅页面变更并在内容更新时收到推送
- 抓取需登录的内部面板或付费研究页面

## 场景标签

`网页抓取` `语音识别` `OCR` · 领域:效率与自动化

## 证据(README 行号)

> L14: Token-optimized web fetcher + multilingual ASR + URL watcher. MCP 2025-11-25 and 2026-07-28 (partial: a call that d
> L18: nab is a single Rust binary that does three things very well: it **fetches** any URL as clean markdown (with your r
> L58: |`nab-mcp`|MCP 2025-11-25 and 2026-07-28 server. stdio + Streamable HTTP. 12 tools, 4 prompts, 2+N resources, struc

## 星数曲线

```mermaid
xychart-beta
    title "MikkoParkkola/nab 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-06", "2026-12-22"]
    y-axis "stars" 17 --> 21
    line [18, 19, 20, 20]
```

2026-11-23 18 → 2026-12-22 20（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `6a130af27d2a` · [字段定义](../../DATASET.md)*
