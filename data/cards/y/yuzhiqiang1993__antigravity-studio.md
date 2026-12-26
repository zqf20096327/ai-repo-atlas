# yuzhiqiang1993/antigravity-studio

⭐ 111 · Go · MIT · 推送 2026-12-25 · [GitHub](https://github.com/yuzhiqiang1993/antigravity-studio) · [官网](https://yuzhiqiang1993.github.io/antigravity-studio/) · 个人维护 · 中文 README

**给 Antigravity 用户的本地多账号调度与模型代理桌面工具**

面向 Antigravity App/IDE/CLI/VS Code 插件四个客户端的本地调度工具：统一管理多个 Google 账号池（故障转移/重置优先/粘性会话/负载均衡四种策略），本地代理监听 127.0.0.1:8321；支持 BYOK 接入 30 多个预设服务商与本地模型、子代理分流到其他模型、跨端会话汇总与 AI 生成标题、本地 Token 用量统计与网络体检、主题广场 UI 增强。纯本地运行，无中转服务器；数据存本地，应用内更新校验 Ed25519 签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多账号池四种调度策略（故障转移/重置优先/粘性会话/负载均衡）
- BYOK 内置 30 多个预设，含本地 Ollama、LM Studio、vLLM
- 四个客户端自动识别接入本地代理，子代理可分角色路由到其他模型
- 本地 Token 用量统计、调用日志与网络体检

## 适用场景

- 多个 Google 账号撞限流时自动切号继续用 Antigravity
- 自带 Key 让 Antigravity 客户端走 DeepSeek 或本地 Ollama 等模型
- 把调研、审查等子代理任务分流到更便宜的模型额度
- 按时间段统计 Token 花费与缓存命中率

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: 给 Antigravity 用的桌面端多账号调度与模型代理工具。纯本地运行，没有中转服务器。
> L29: - **自带 Key 接第三方和本地模型（BYOK）**：内置 30 多个预设，OpenAI、Anthropic、Gemini、Vertex AI（支持直接拖入服务账号 JSON 走项目赠金）、DeepSeek、OpenRoute
> L27: - **四个客户端都能接**：Antigravity App、Antigravity IDE、Antigravity CLI 和 VS Code 插件自动识别，点一下就能接入本地代理或切回官方直连。桌面端支持填附加启动参数，启动前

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `7bdbb741f612` · [字段定义](../../DATASET.md)*
