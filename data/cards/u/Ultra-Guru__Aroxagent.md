# Ultra-Guru/Aroxagent

⭐ 28 · Kotlin · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/Ultra-Guru/Aroxagent) · [官网](https://ultra-guru.github.io/Aroxagent/) · 个人维护 · 中文 README

**把 AI 编码工作台装进 Android 手机的自主 Agent 应用**

开源 Android 端 AI 编码工作台：接入任意 OpenAI 兼容 LLM 端点（BYO-LLM），内置 313 个静态注册工具、PRoot 沙箱 Ubuntu 24.04 终端、41 个浏览器自动化工具、apex-kit-memory 认知记忆系统与 Root/Shizuku/Shell 三级权限执行链。提供 BUILD/PLAN/GOAL 三种工作模式，MCP、技能、市场、插件四层扩展。以 APK 发布（Android 8.0+，arm64/universal），无需服务器或 PC。聊天模式已剥离至独立项目 Theocracy，License 标注为 UGRL v1.0 restricted。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BYO-LLM：任意 OpenAI 兼容端点接入，含 Key 池轮换与多模型角色路由
- PRoot 沙箱 Ubuntu 24.04 终端，免 Root 运行真 apt 与 C++ PTY
- 313 个工具 + 八层执行硬化，支持 MCP/技能/市场/插件四层扩展
- Root→Shizuku→沙箱 shell 三级权限自动降级执行链

## 适用场景

- 在无 PC/服务器的场景下用手机运行 AI 编码 Agent
- 在手机上通过 Linux 终端执行 apt 安装与 bash 脚本任务
- 对网页做 DOM 级自动化操作与批量动作
- 接入局域网 Ollama 或 DeepSeek/OpenRouter 等端点驱动任务

## 场景标签

`编码 Agent` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: 一个开源的 Android 端 AI 编码工作台：OpenAI 兼容流式 LLM 接入、双推理内核
> L87: |任一 **OpenAI 兼容端点**：OpenAI（含 o1/o3/o4-mini/gpt-5 严格推理模型）/ DeepSeek / Qwen(DashScope) / OpenRouter / Gemini OpenAI 兼
> L123: > **这一切跑在一台普通 Android 手机上。** 不需要服务器，不需要 PC 伴侣，

## 星数曲线

```mermaid
xychart-beta
    title "Ultra-Guru/Aroxagent 星数(近 8 点)"
    x-axis ["2026-12-07", "2026-12-15", "2026-12-16", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-30", "2027-01-02"]
    y-axis "stars" 21 --> 29
    line [22, 23, 24, 25, 26, 27, 28, 28]
```

2026-12-07 22 → 2027-01-02 28（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `ec5090248b56` · [字段定义](../../DATASET.md)*
