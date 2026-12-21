# Yhoanes/openclaw-android

⭐ 4 · Python · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/Yhoanes/openclaw-android) · [官网](https://yhoanes.github.io/openclaw-android/) · 个人维护

**在 Android ARM64 上本地运行 OpenClaw AI 网关与 Agent**

将完整 OpenClaw Gateway（v2026.12.1）以原生 ARM64 APK 形式直接运行在 Android 设备上：通过 Linux 内核 execve() 启动内置 Node.js v24 运行时，无需 PRoot、Termux、Docker 或 Gradle。提供 Control UI、多 Agent 编排、MCP 服务器目录、多渠道消息集成（WhatsApp/Telegram/Discord/Slack/WebChat）及 sqlite-vec 向量记忆。用户在 Settings 中连接模型提供商后使用；支持 GitHub Releases 的 RSA-4096 签名 OTA 更新，也可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 设备端直接运行 OpenClaw Gateway 与 Control UI（127.0.0.1:18789）
- 多模型路由：Gemini、OpenAI、Anthropic、OpenRouter 或自定义端点
- 内置原生 ARM64 Rust MCP 插件目录，一键安装
- RSA-4096 证书校验的 OTA 更新，替代桌面 npm 更新器

## 适用场景

- 在手机上本地运行多渠道 AI Agent 网关
- 无需桌面/VPS 即可管理 Agent、模型与消息渠道
- 一键安装 ARM64 MCP 工具扩展设备端能力

## 场景标签

`模型网关` `多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L23: **OpenClaw for Android (`com.ow.app`, `v2026.12.1-r1`)** runs the complete **OpenClaw `v2026.12.1` Gateway** (with 
> L64: |**Full On-Device OpenClaw `v2026.12.1` Gateway**|Runs the authentic OpenClaw Gateway (`openclaw gateway run --port

## 星数曲线

```mermaid
xychart-beta
    title "Yhoanes/openclaw-android 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-20", "2026-12-21"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-12 3 → 2026-12-21 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `c50d7f69eec5` · [字段定义](../../DATASET.md)*
