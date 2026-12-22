# yuzhiqiang1993/antigravity-studio

⭐ 104 · Go · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/yuzhiqiang1993/antigravity-studio) · [官网](https://yuzhiqiang1993.github.io/antigravity-studio/) · 个人维护 · 中文 README

**给 Antigravity 用户的本地多账号调度与模型代理桌面工具**

面向 Antigravity App/IDE/CLI/VS Code 插件用户的桌面管理工具：通过本地 127.0.0.1 环回代理接入四类客户端，提供多 Google 账号池调度（故障转移/重置优先/粘性会话/负载均衡四种策略）、BYOK 接入 30 多个第三方及本地模型预设、子代理按角色分流、跨端会话汇总、本地 Token 用量统计与网络体检。纯本地运行、无遥测；更新强制 Ed25519 签名与 SHA-256 校验；macOS 未公证、Windows 无商业签名证书，首次打开需手动处理系统拦截。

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

- 多账号池调度：四种策略，同时盯 5 小时与周额度
- BYOK 内置 30+ 预设，覆盖 OpenAI/Anthropic/Gemini 及本地 Ollama/vLLM/LM Studio
- Composer HUD 输入框状态栏与中枢拓扑可视化路由决策
- 本地 Token 用量拆解、日志审查与网络体检排障

## 适用场景

- 管理多个 Google 账号并在撞限流时自动切换
- 用自己的 API Key 在 Antigravity 里接第三方或本地模型
- 把子代理任务分流到便宜模型以节省主力额度
- 本地统计和排查模型调用的用量与网络问题

## 场景标签

`模型网关` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: 给 Antigravity 用的桌面端多账号调度与模型代理工具。纯本地运行，无遥测，没有中转服务器。
> L26: - **四个客户端都能接**：Antigravity App、Antigravity IDE、Antigravity CLI 和 VS Code 插件自动识别，点一下就能接入本地代理或切回官方直连。桌面端支持填附加启动参数，启动前
> L28: - **自带 Key 接第三方和本地模型（BYOK）**：内置 30 多个预设，OpenAI、Anthropic、Gemini、Vertex AI（支持直接拖入服务账号 JSON 走项目赠金）、DeepSeek、OpenRoute

## 星数曲线

```mermaid
xychart-beta
    title "yuzhiqiang1993/antigravity-studio 星数(近 19 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 45 --> 109
    line [50, 52, 57, 58, 60, 62, 67, 71, 76, 79, 80, 81, 82, 83, 85, 91, 95, 97, 104]
```

2026-11-23 50 → 2026-12-22 104（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `3611e96b248b` · [字段定义](../../DATASET.md)*
