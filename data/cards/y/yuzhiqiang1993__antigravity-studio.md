# yuzhiqiang1993/antigravity-studio

⭐ 62 · MIT · 推送 2026-12-04 · [GitHub](https://github.com/yuzhiqiang1993/antigravity-studio) · 个人维护 · 中文 README

**Antigravity 多账号管理与本地模型代理桌面客户端（BYOK）**

跨平台桌面应用，为 Antigravity App/IDE/CLI/VS Code 插件四端提供本地网关代理：集中管理多个 Google 账号并按故障转移、重置优先、粘性会话、负载均衡等策略调度请求；通过 BYOK 预设接入第三方与本地模型服务；提供跨端会话汇总、AI 标题生成、用量统计、调用日志与 Ed25519 签名校验的自动更新。数据全部留在本机，无遥测。安装包未经 macOS 公证与 Windows 代码签名，需手动解除隔离或添加排除项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 账号池四种调度策略与按账号独立出站代理（HTTP/SOCKS5）
- 内置 30+ 服务商预设，含 Ollama、LM Studio、vLLM 本地服务
- 四端一键接管代理与直连恢复，运行概览展示路由与在途请求
- 自动更新强制校验 Ed25519 签名与 SHA-256 摘要

## 适用场景

- 多个 Google 账号轮换，避免单号高频调用触发限流
- 在 Antigravity 里接入自己持有的 DeepSeek、Claude 或本地 Ollama 模型
- 统一查看四端历史会话与 Token 用量、费用估算
- 按账号剩余配额自动分流编码代理请求

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: Antigravity Studio 是一款桌面端多账号管理与本地模型代理工具，适配 **Antigravity App、Antigravity IDE、Antigravity CLI 和 VS Code 插件**。平时用 Anti
> L32: 开启账号池后，本地网关会在后台按所选策略分配请求：
> L52: - 包括 OpenAI、Anthropic、Gemini、Google Vertex AI（支持 API Key 或服务账号 JSON）、DeepSeek、OpenRouter、硅基流动、阿里云百炼、火山引擎方舟、Kimi、智谱，

## 星数曲线

```mermaid
xychart-beta
    title "yuzhiqiang1993/antigravity-studio 星数(近 15 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-05"]
    y-axis "stars" 28 --> 65
    line [36, 31, 37, 42, 44, 45, 47, 48, 49, 50, 52, 57, 58, 60, 62]
```

2026-11-02 36 → 2026-12-05 62（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `dadfd21e0a53` · [字段定义](../../DATASET.md)*
