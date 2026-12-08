# lidge-jun/opencodex

⭐ 18,913 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/lidge-jun/opencodex) · [官网](https://opencodex.me/) · 个人维护

**本地网关代理：让 Codex/Claude Code 等编码工具使用任意 LLM**

opencodex 是运行在本地的协议转换网关，接收 Responses、Chat Completions 和 Anthropic Messages 三类 API，将请求翻译为各提供商的格式，透传流式、工具调用、推理与图像。面向使用 Codex、Claude Code、Claude Desktop、Grok Build 等编码工具并希望更换底层模型的开发者。机制上支持 40+ 内置提供商、provider/model 路由语法、跨提供商的 failover/加权轮询 Combo、子代理路由，以及 OAuth 免 API key 登录。CLI 经 npm 安装（Node 18+），另提供 macOS/Windows/Linux 桌面包；`ocx stop` 可恢复 Codex 原始配置。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 0.8 天,年发版 100,224 位贡献者
- 涨星:近 1 天 **+59**(自 20261016 起算)
- 安装:npm 包 `@bitkyc08/opencodex` 月下载 97,261
- 平台:WINDOWS / MACOS / LINUX · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 本地网关翻译 Responses/Chat Completions/Anthropic Messages 三类 API
- 40+ 内置提供商与任意 OpenAI 兼容端点
- provider/model 路由语法与跨提供商 failover/加权轮询 Combo
- Web dashboard 显示提供商状态、OAuth 与实时请求日志

## 适用场景

- 让 Codex CLI 改用 Claude、Gemini 或本地 Ollama 模型
- 统一管理多个模型提供商的账号与 API key
- 为非 OpenAI 模型补充网页搜索与图像理解
- 在代理层做故障切换与多模型轮询

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L50: opencodex is a lightweight local gateway between your coding tools and your model providers. It
> L129: - **Use any LLM with Codex, Claude Code, Claude Desktop, and Grok Build** — 40+ providers out of

## 星数曲线

```mermaid
xychart-beta
    title "lidge-jun/opencodex 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 18239 --> 18952
    line [18298, 18359, 18399, 18441, 18487, 18532, 18575, 18599, 18613, 18637, 18666, 18685, 18697, 18709, 18728, 18750, 18765, 18775, 18776, 18790, 18829, 18855, 18868, 18879, 18891, 18893, 18893]
```

2026-11-08 18,298 → 2026-12-08 18,893（+595）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `ee9c2bffc738` · [字段定义](../../DATASET.md)*
