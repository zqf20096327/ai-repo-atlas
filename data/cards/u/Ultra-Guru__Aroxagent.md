# Ultra-Guru/Aroxagent

⭐ 24 · Kotlin · NOASSERTION · 推送 2026-12-13 · [GitHub](https://github.com/Ultra-Guru/Aroxagent) · [官网](https://ultra-guru.github.io/Aroxagent/) · 个人维护 · 中文 README

**把 AI 编码智能体工作台装进 Android 手机的应用**

面向 Android 端的自主 AI 编码智能体应用：通过 OpenAI 兼容协议接入用户自备的 LLM（BYO-LLM），提供 238 个静态注册工具、PRoot 沙箱化的 Ubuntu 24.04 终端、41 个浏览器自动化工具、认知记忆系统与 Root/Shizuku/Shell 三级权限执行链，并通过 MCP、技能、市场、插件四层扩展。全部功能运行在手机本机，不依赖服务器或 PC；要求 Android 8.0+，从 Releases 获取 APK。纯聊天模式已移出本仓库转至独立项目 Theocracy。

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

- OpenAI 兼容流式 LLM 接入，支持多模型角色路由与 Key 池轮换
- PRoot 沙箱 Ubuntu 24.04 终端，支持 apt 与原生 C++ PTY
- 238 个静态注册工具与 41 个浏览器自动化工具
- MCP（7 台内置服务器）× 技能 × 市场 × 插件四层扩展

## 适用场景

- 在没有 PC 的场景下用手机完成编码与终端操作任务
- 在 Android 设备上跑网页自动化浏览器智能体
- 接入局域网 Ollama 或各家 OpenAI 兼容端点做本地智能体闭环

## 场景标签

`编码 Agent` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: 一个开源的 Android 端 AI 编码工作台：OpenAI 兼容流式 LLM 接入、四条思考逻辑线
> L87: |任一 **OpenAI 兼容端点**：OpenAI（含 o1/o3/o4-mini/gpt-5 严格推理模型）/ DeepSeek / Qwen(DashScope) / OpenRouter / Gemini OpenAI 兼
> L114: |🖐️|**工具系统 V5**|**238 个静态注册工具**（v4 渐进披露：77 个 CORE 常驻，按需展开）+ 八层执行硬化（超时/重试/限流/熔断/追踪/批量/组合动作/环境门控）+ MCP/技能/插件动态扩展|

## 星数曲线

```mermaid
xychart-beta
    title "Ultra-Guru/Aroxagent 星数(近 4 点)"
    x-axis ["2026-12-07", "2026-12-15", "2026-12-16", "2026-12-19"]
    y-axis "stars" 21 --> 25
    line [22, 23, 24, 24]
```

2026-12-07 22 → 2026-12-19 24（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `0565f57a0754` · [字段定义](../../DATASET.md)*
