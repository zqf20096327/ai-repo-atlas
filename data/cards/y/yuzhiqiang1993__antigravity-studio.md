# yuzhiqiang1993/antigravity-studio

⭐ 67 · MIT · 推送 2026-12-06 · [GitHub](https://github.com/yuzhiqiang1993/antigravity-studio) · 个人维护 · 中文 README

**Antigravity 用户的多账号调度与本地模型代理网关**

面向 Google Antigravity 用户（App/IDE/CLI/VS Code 四类客户端）的桌面端代理与账号调度工具：本地监听 127.0.0.1:8321 接管请求，撞限流或额度不足时按故障转移、重置优先、粘性会话、负载均衡四种策略在账号池内换号；支持单账号 HTTP/SOCKS5 出站代理、BYOK 接第三方与本地模型、子代理分流路由、跨端会话汇总与 Token 用量/花费统计。数据全部存本地，无遥测。提供 macOS/Windows/Linux 安装包，应用内更新校验 Ed25519 签名。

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

- 多账号池四种调度策略：故障转移、重置优先、粘性会话、负载均衡
- BYOK 内置 30+ 服务商预设，含本地 Ollama/LM Studio/vLLM
- 单账号独立 HTTP/SOCKS5 出站代理
- 本地 Token 拆解统计、调用日志与网络体检

## 适用场景

- 多个 Google 账号轮流接力避免 Antigravity 额度中断
- 用自有 Key 将 Claude/DeepSeek 或本地模型接入 Antigravity
- 统计和审查各端会话的 Token 花费与选号决策

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: 给 Antigravity 用的桌面端多账号调度与模型代理工具。纯本地运行，无遥测，没有中转服务器。
> L27: - **多账号池，撞限流自己切**：把多个 Google 账号放进一个面板，统一看 Gemini 和 Claude 两个池子的 5 小时与周配额。开账号池后有四种策略可选：主号优先的故障转移、谁快重置先用谁的重置优先、保缓存命中的
> L28: - **自带 Key 接第三方和本地模型（BYOK）**：内置 30 多个预设，OpenAI、Anthropic、Gemini、Vertex AI（支持直接拖入服务账号 JSON 走项目赠金）、DeepSeek、OpenRoute

## 星数曲线

```mermaid
xychart-beta
    title "yuzhiqiang1993/antigravity-studio 星数(近 16 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 28 --> 70
    line [31, 37, 42, 44, 45, 47, 48, 49, 50, 52, 57, 58, 60, 62, 67, 67]
```

2026-11-07 31 → 2026-12-07 67（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `aa668972a905` · [字段定义](../../DATASET.md)*
