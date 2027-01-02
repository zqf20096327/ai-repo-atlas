# MikkoParkkola/nab

⭐ 21 · Rust · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/MikkoParkkola/nab) · [官网](https://mikkoparkkola.github.io/nab/) · 个人维护

**给 AI 助手用的本地网页/音视频内容转 LLM 可读文本工具**

单个 Rust 二进制，提供三种能力：将任意 URL 抓取为干净 markdown（利用浏览器 Cookie、1Password 自动登录、指纹伪装绕过反爬）；对音视频进行设备端多语言 ASR 转写与说话人分离；监视 URL 变更并通过 MCP 资源推送通知。全部本地运行，无 API key，不调用在线模型；内置默认开启的提示注入防御（Secure Ingestion 与 YARA-X 签名守卫）。以 CLI、MCP server 和 Claude Code 插件形式分发，输出面向 LLM 上下文窗口优化（BM25 查询聚焦抽取、token 预算）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制提供 CLI、MCP server（12 工具）与 Claude Code 插件
- 设备端音视频转写与说话人分离（FluidAudio/sherpa-onnx/whisper，含中文等扩展语言）
- 浏览器 Cookie/1Password 自动登录与反爬绕过的认证抓取
- 默认开启的提示注入检测与 YARA-X 签名脱敏

## 适用场景

- 让 Claude Code/Cursor 等 agent 抓取网页为低 token 的 markdown
- 本地转写会议录音或视频并区分说话人
- 订阅页面/RSS 变更并接收推送通知
- 拦截网页中隐藏的提示注入指令

## 场景标签

`语音识别` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L20: nab is a single Rust binary that does three things very well: it **fetches** any URL as clean markdown (with your r
> L60: |`nab-mcp`|MCP 2025-11-25 and 2026-07-28 server. stdio + Streamable HTTP. 12 tools, 3 prompts, 2+N resources, struc

## 星数曲线

```mermaid
xychart-beta
    title "MikkoParkkola/nab 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-30", "2027-01-02"]
    y-axis "stars" 18 --> 22
    line [19, 20, 21, 21]
```

2026-12-04 19 → 2027-01-02 21（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `654082a11395` · [字段定义](../../DATASET.md)*
