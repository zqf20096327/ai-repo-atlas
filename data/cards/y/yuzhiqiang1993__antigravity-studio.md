# yuzhiqiang1993/antigravity-studio

⭐ 111 · Go · MIT · 推送 2026-12-26 · [GitHub](https://github.com/yuzhiqiang1993/antigravity-studio) · [官网](https://yuzhiqiang1993.github.io/antigravity-studio/) · 个人维护 · 中文 README

**给 Antigravity 客户端做多账号调度与模型代理的桌面工具**

面向 Antigravity App/IDE/CLI/VS Code 插件四类客户端的本地桌面工具：通过本地环回代理（默认 127.0.0.1:8321）接管请求，提供多 Google 账号池调度（故障转移/重置优先/粘性会话/负载均衡四种策略）、BYOK 接入 30 多个第三方与本地模型预设、子代理按角色分流路由、跨端会话汇总、本地 Token 用量统计与网络体检。纯本地运行，无中转服务器；macOS/Windows/Linux 提供安装包，更新带 Ed25519 签名校验。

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

- 多账号池四种调度策略，统一监控 Gemini 与 Claude 的 5 小时与周额度
- BYOK 内置 30+ 预设，覆盖第三方 API 与 Ollama/LM Studio/vLLM 本地后端
- 跨端会话汇总与 AI 生成标题、输入框状态栏（Composer HUD）
- 本地 Token 拆解用量统计、完整请求日志与网络体检

## 适用场景

- 多个 Google 账号自动接力，避免单号撞限流中断编码
- 用自己的 API Key 在 Antigravity 里接第三方或本地模型
- 查看各项目 Token 消耗、缓存命中率与估算花费
- 为子代理任务单独指定便宜模型以节省主力额度

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: 给 Antigravity 用的桌面端多账号调度与模型代理工具。纯本地运行，没有中转服务器。
> L26: - **四个客户端都能接**：Antigravity App、Antigravity IDE、Antigravity CLI 和 VS Code 插件自动识别，点一下就能接入本地代理或切回官方直连。桌面端支持填附加启动参数，启动前
> L28: - **自带 Key 接第三方和本地模型（BYOK）**：内置 30 多个预设，OpenAI、Anthropic、Gemini、Vertex AI（支持直接拖入服务账号 JSON 走项目赠金）、DeepSeek、OpenRoute

## 星数曲线

```mermaid
xychart-beta
    title "yuzhiqiang1993/antigravity-studio 星数(近 22 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 47 --> 116
    line [52, 57, 58, 60, 62, 67, 71, 76, 79, 80, 81, 82, 83, 85, 91, 95, 97, 104, 106, 107, 109, 111]
```

2026-11-27 52 → 2026-12-26 111（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `40dc742568dd` · [字段定义](../../DATASET.md)*
