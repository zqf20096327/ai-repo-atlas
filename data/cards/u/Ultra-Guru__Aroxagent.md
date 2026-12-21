# Ultra-Guru/Aroxagent

⭐ 25 · Kotlin · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/Ultra-Guru/Aroxagent) · [官网](https://ultra-guru.github.io/Aroxagent/) · 个人维护 · 中文 README

**跑在 Android 手机上的 AI 编码智能体工作台，313 工具+PRoot Ubuntu 终端**

一个开源 Android 应用（Kotlin/Jetpack Compose，Android 8.0+），将 AI 编码智能体完整运行在手机上：通过 OpenAI 兼容协议接入用户自选 LLM（BYO-LLM），提供 313 个静态注册工具、PRoot 沙箱化 Ubuntu 24.04 终端（免 Root，rooted 设备可切 chroot）、41 个浏览器自动化工具、认知记忆系统、Root→Shizuku→沙箱三级权限执行链，以及 MCP/技能/市场/插件四层扩展。提供 BUILD/PLAN/GOAL 三种工作模式。安装途径为 GitHub Releases 的 APK，应用内支持 VCDIFF 增量更新；无需服务器或 PC 伴侣。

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

- BYO-LLM：配置任意 OpenAI 兼容端点即可使用
- PRoot 沙箱运行 Ubuntu 24.04，支持 apt 安装与真 PTY
- 313 个静态注册工具 + MCP/技能/插件动态扩展
- 三级权限执行链：Root→Shizuku→沙箱自动降级

## 适用场景

- 在没有 PC 的场合用手机完成编码、终端操作与网页自动化
- 日常 Android 设备上跑长任务智能体并保留检查点续跑
- 通过 MCP 让局域网内 PC 消费手机端能力

## 场景标签

`编码 Agent` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: 一个开源的 Android 端 AI 编码工作台：OpenAI 兼容流式 LLM 接入、双推理内核
> L14: MCP × 技能 × 市场 × 插件四层扩展 —— 全部跑在一台手机上，无需服务器，无需 PC。
> L123: > **这一切跑在一台普通 Android 手机上。** 不需要服务器，不需要 PC 伴侣，

## 星数曲线

```mermaid
xychart-beta
    title "Ultra-Guru/Aroxagent 星数(近 4 点)"
    x-axis ["2026-12-07", "2026-12-15", "2026-12-16", "2026-12-21"]
    y-axis "stars" 21 --> 26
    line [22, 23, 24, 25]
```

2026-12-07 22 → 2026-12-21 25（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f8cfdfe39bda` · [字段定义](../../DATASET.md)*
