# bilimamaqiu/Drawork

⭐ 4 · Kotlin · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/bilimamaqiu/Drawork) · [官网](https://github.com/bilimamaqiu/Drawork/releases/latest) · 组织维护 · 中文 README

**安卓端本地 AI 执行内核 + 三官方 CLI 编码代理宿主**

一个原生 Android 应用，内置执行内核（CPython 3.13 JNI、Node.js 26、Eclipse JGit、Sherpa-ONNX 离线语音、52 个本地工具、MCP、@Subagents、会话回滚）并通过 PRoot 无 root 运行三个官方 CLI 后端：OpenAI Codex、DeepSeek DSH、Google Antigravity agy。面向需要在手机上运行编码代理的开发者，凭据存于 AndroidKeyStore，纯 BYOK；许可为 Apache-2.0 附加 NO CLAUDE 排除条款，移除 Anthropic 相关内容。提供 Lite 与 Full 两种 APK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地执行内核：CPython 3.13 + Node.js 26 + JGit + 52 个本地工具 + MCP
- PRoot 无 root 隔离运行官方 Codex / DeepSeek DSH / Antigravity agy CLI
- AndroidKeyStore AES-256-GCM 硬件凭据保险库，零遥测
- 双 Phone-use 引擎：42 个零权限 Intent/DeepLink 动作 + WebView 白名单

## 适用场景

- 在 Android 手机上运行官方编码 CLI 代理做代码工作
- 需要本地 Python/Node 执行环境并配合 LLM 工具调用
- 在无 root 设备上隔离托管多个代理后端并随时热切换

## 场景标签

`编码 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L16:  An on-device Android AI execution kernel + 3 isolated official CLI backends in one native app.
> L29: > **Not a thin chat wrapper, and no scary terminal windows.** Drawork pairs a native Android execution kernel (**CP
> L39: - **Rootless 3-Backend Official CLI Hub (Zero Root · Zero Termux · Zero Terminal UI)**: Runs unmodified official **

## 星数曲线

```mermaid
xychart-beta
    title "bilimamaqiu/Drawork 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-26 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `7ba037358a8f` · [字段定义](../../DATASET.md)*
