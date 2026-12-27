# yuzhiqiang1993/antigravity-studio

⭐ 111 · Go · MIT · 推送 2026-12-27 · [GitHub](https://github.com/yuzhiqiang1993/antigravity-studio) · [官网](https://yuzhiqiang1993.github.io/antigravity-studio/) · 个人维护 · 中文 README

**Antigravity 桌面端的多账号调度与本地模型代理工具**

面向 Antigravity 客户端（App/IDE/CLI/VS Code 插件）的本地工具：在 127.0.0.1 环回监听接收客户端请求，提供多 Google 账号池调度（故障转移/重置优先/粘性会话/负载均衡四种策略）、BYOK 接第三方与本地模型、子代理分流路由、跨端会话汇总与 AI 起名、Token 拆解用量统计、调用日志与网络体检。纯本地运行无中转服务器，应用内更新强制校验 Ed25519 签名；限声明为独立第三方工具，与官方无关联。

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

- 四个 Antigravity 客户端自动识别接入本地代理或切回官方直连
- 多账号池四种调度策略，统一看 Gemini 与 Claude 池子的 5 小时与周额度
- BYOK 内置 30 多个服务商预设，含本地 Ollama、LM Studio、vLLM
- 本地用量统计、调用日志、网络体检与可选端到端加密多机同步

## 适用场景

- 管理多个 Google 账号并自动应对限流切换
- 用自己的 API Key 在 Antigravity 里接入 DeepSeek、本地模型等
- 统计 Token 花费、缓存命中率并排查请求故障
- 给 Antigravity 客户端换主题并增强输入框状态栏

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: 给 Antigravity 用的桌面端多账号调度与模型代理工具。纯本地运行，没有中转服务器。
> L28: - **四个客户端都能接**：Antigravity App、Antigravity IDE、Antigravity CLI 和 VS Code 插件自动识别，点一下就能接入本地代理或切回官方直连。桌面端支持填附加启动参数，启动前
> L30: - **自带 Key 接第三方和本地模型（BYOK）**：内置 30 多个预设，OpenAI、Anthropic、Gemini、Vertex AI（支持直接拖入服务账号 JSON 走项目赠金）、DeepSeek、OpenRoute

## 星数曲线

```mermaid
xychart-beta
    title "yuzhiqiang1993/antigravity-studio 星数(近 22 点)"
    x-axis ["2026-11-28", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 52 --> 116
    line [57, 58, 60, 62, 67, 71, 76, 79, 80, 81, 82, 83, 85, 91, 95, 97, 104, 106, 107, 109, 111, 111]
```

2026-11-28 57 → 2026-12-27 111（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `825ff12c4407` · [字段定义](../../DATASET.md)*
