# swk-tools/threebot

⭐ 149 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/swk-tools/threebot) · [官网](https://threebot.dev/) · 组织维护

**自托管个人 AI 助手应用：在自有订阅或本地模型上运行多 Bot**

基于 T3 Code 构建的开源自托管个人 AI agents 应用，MIT 许可。每个 Bot 是一个长期运行的 T3 线程，带 Markdown 记忆、定时例程、加密登录保险库、连接的应用、多 Bot 房间与 8 种语言的手机消息端。Bot 使用用户已订阅的 T3 Code 提供商或本地模型，不转售 AI、零加价；每次更新校验 SHA-256，启动失败自动回滚。依赖 Node.js 22.18+ 与 T3 Code（安装器可代为获取）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 Bot 为可随时查看或接管的 T3 线程，支持子代理与跨机线程组
- 模型选择器接入 Claude、Codex、Gemini、Ollama 等 T3 Code 提供商
- 定时例程带回退链，模型耗尽/限流时切换备用模型
- 一键 Tailscale/Cloudflare Tunnel 远程访问，iOS/Android 伴随应用

## 适用场景

- 用自己的 AI 订阅在本地运行个人助手
- 定时例程自动执行每周任务
- 通过手机消息端与家中机器上的 Bot 对话

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L21: **Threebot** is an open-source, self-hosted personal AI agents app built on T3 Code. It is a free, MIT-licensed **G
> L91: |**Models & pricing**|Bring any T3 Code provider (Claude, Codex, Gemini/Antigravity, Cursor, Grok Build, OpenCode, 

## 星数曲线

```mermaid
xychart-beta
    title "swk-tools/threebot 星数(近 18 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 55 --> 157
    line [63, 66, 70, 72, 73, 76, 79, 103, 109, 113, 116, 124, 131, 133, 141, 145, 147, 149]
```

2026-11-30 63 → 2026-12-21 149（+86）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `74f0967dedc6` · [字段定义](../../DATASET.md)*
