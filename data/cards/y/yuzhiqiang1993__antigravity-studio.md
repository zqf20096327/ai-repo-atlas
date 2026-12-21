# yuzhiqiang1993/antigravity-studio

⭐ 97 · Go · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/yuzhiqiang1993/antigravity-studio) · [官网](https://yuzhiqiang1993.github.io/antigravity-studio/) · 个人维护 · 中文 README

**给 Antigravity 用户的本地多账号调度与模型代理网关**

桌面端工具，为 Google Antigravity 的 App/IDE/CLI/VS Code 四类客户端提供本地代理（127.0.0.1:8321）与多 Google 账号池调度：按故障转移、重置优先、粘性会话、负载均衡四种策略在撞限流时自动换号；支持单账号独立 HTTP/SOCKS5 出站代理、BYOK 接入第三方与本地模型、子代理分角色路由、跨端会话汇总、Token 用量统计与调用日志。提供 macOS/Windows/Linux 安装包，更新经 Ed25519 签名校验，纯本地运行无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多账号池四种调度策略，5h 与周额度双阈值自动换号
- BYOK 内置 30 多个服务商预设，含 Ollama/LM Studio/vLLM 本地模型
- 本地 Token 拆解用量统计、调用日志与网络体检
- 应用内更新强制校验 Ed25519 签名与 SHA-256

## 适用场景

- 多个 Google 账号额度不够用时自动接力换号
- 给 Antigravity 各客户端统一接第三方或本地模型
- 统计和核查各客户端的模型调用开销与日志

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: 给 Antigravity 用的桌面端多账号调度与模型代理工具。纯本地运行，无遥测，没有中转服务器。
> L27: - **多账号池，撞限流自己切**：把多个 Google 账号放进一个面板，统一看 Gemini 和 Claude 两个池子的 5 小时与周额度。开账号池后有四种策略可选：主号优先的故障转移、谁快重置先用谁的重置优先、保缓存命中的
> L28: - **自带 Key 接第三方和本地模型（BYOK）**：内置 30 多个预设，OpenAI、Anthropic、Gemini、Vertex AI（支持直接拖入服务账号 JSON 走项目赠金）、DeepSeek、OpenRoute

## 星数曲线

```mermaid
xychart-beta
    title "yuzhiqiang1993/antigravity-studio 星数(近 18 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 46 --> 101
    line [50, 52, 57, 58, 60, 62, 67, 71, 76, 79, 80, 81, 82, 83, 85, 91, 95, 97]
```

2026-11-22 50 → 2026-12-21 97（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `1ba6087ce541` · [字段定义](../../DATASET.md)*
