# yuzhiqiang1993/antigravity-studio

⭐ 111 · Go · MIT · 推送 2026-12-27 · [GitHub](https://github.com/yuzhiqiang1993/antigravity-studio) · [官网](https://yuzhiqiang1993.github.io/antigravity-studio/) · 个人维护 · 中文 README

**给 Antigravity 用户的桌面端多账号调度与本地模型代理工具**

面向 Antigravity App/IDE/CLI/VS Code 插件用户的桌面工具：在本地起环回代理（默认 127.0.0.1:8321），提供多 Google 账号池调度（故障转移/重置优先/粘性会话/负载均衡四种策略）、BYOK 接第三方与本地模型（30 多个预设）、子代理分角色分流、跨端会话汇总与 AI 生成标题、Token 用量统计与网络体检、主题广场与 Composer HUD 输入框状态栏。纯本地运行，无中转服务器；更新校验 Ed25519 签名。macOS/Windows/Linux 提供安装包。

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

- 多 Google 账号池调度，四种切换策略，统一看 Gemini 与 Claude 额度
- BYOK 内置 30 多个预设，含 OpenAI/Anthropic/DeepSeek 及本地 Ollama/LM Studio/vLLM
- 本地环回代理接入四个 Antigravity 客户端，含子代理分角色路由
- 本地 Token 拆解用量统计、调用日志与网络体检

## 适用场景

- 多个 Google 账号轮换使用 Antigravity，自动避开限流
- 自带 Key 让 Antigravity 客户端调用 DeepSeek 或本地模型
- 统计各模型 Token 用量、缓存命中率与花费
- 给 Antigravity IDE/App 换主题、装输入框状态栏

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: 给 Antigravity 用的桌面端多账号调度与模型代理工具。纯本地运行，没有中转服务器。
> L41: - **自带 Key 接第三方和本地模型（BYOK）**：内置 30 多个预设，OpenAI、Anthropic、Gemini、Vertex AI（支持直接拖入服务账号 JSON 走项目赠金）、DeepSeek、OpenRoute
> L103:                        ▼  本地请求发往 127.0.0.1:8321（仅环回监听，端口可改）

## 星数曲线

```mermaid
xychart-beta
    title "yuzhiqiang1993/antigravity-studio 星数(近 22 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-29"]
    y-axis "stars" 52 --> 116
    line [57, 58, 60, 62, 67, 71, 76, 79, 80, 81, 82, 83, 85, 91, 95, 97, 104, 106, 107, 109, 111, 111]
```

2026-11-30 57 → 2026-12-29 111（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `3a33fc6f8691` · [字段定义](../../DATASET.md)*
