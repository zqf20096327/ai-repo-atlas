# MikkoParkkola/nab

⭐ 20 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/MikkoParkkola/nab) · [官网](https://crates.io/crates/nab) · 个人维护

**给 LLM agent 用的省 token 网页抓取与本地音视频转写工具**

单一 Rust 二进制，三条主线：将任意 URL 抓取为干净 markdown（带真实浏览器 cookie、1Password 自动登录、passkey、指纹伪装、HTTP/3），本地运行多语言 ASR/说话人分离与 OCR（Parakeet TDT v3、可选 Qwen3-ASR、Apple Vision），并监视 URL 变更推送通知。默认开启提示注入防御（Secure Ingestion 与 YARA-X 签名守卫）。通过 CLI、MCP server（12 工具）与 Claude Code 插件交付，一切本地运行、默认无 API key；两个防御守卫为 Enterprise Edition 模块，商业使用需商业许可。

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

- URL → 干净 markdown 抓取，含浏览器 cookie 注入、passkey 与指纹伪装
- 本地 ASR/说话人分离与 OCR，无云端、默认无 API key，输出按 token 预算塑形
- 默认开启提示注入检测与 YARA-X 签名脱敏
- MCP server 与 Claude Code 插件，多客户端自动安装

## 适用场景

- 让 AI agent 以更少 token 抓取并研究网页内容
- 本地转写音视频并区分说话人
- 监视网页或类 RSS 更新并接收通知
- 访问需登录的内部面板或付费研究页面

## 场景标签

`网页抓取` `语音识别` `OCR` · 领域:效率与自动化

## 证据(README 行号)

> L14: Token-optimized web fetcher + multilingual ASR + URL watcher. MCP 2025-11-25 and 2026-07-28 (partial: a call that d
> L18: nab is a single Rust binary that does three things very well: it **fetches** any URL as clean markdown (with your r
> L58: |`nab-mcp`|MCP 2025-11-25 and 2026-07-28 server. stdio + Streamable HTTP. 12 tools, 4 prompts, 2+N resources, struc

## 星数曲线

```mermaid
xychart-beta
    title "MikkoParkkola/nab 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-06", "2026-12-26"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-27 19 → 2026-12-26 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `2dc1252f799e` · [字段定义](../../DATASET.md)*
