# zyvo9/ZYVO-AI

⭐ 11 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/zyvo9/ZYVO-AI) · 个人维护

**手机 Termux 上零配置运行的 AI 编码 CLI 助手**

基于 opencode 源码交叉编译的 Android 原生编码 CLI，MIT 许可。内置 Zyvo provider，经 OpenRouter 官方 API 预配置 17 个免费模型，无需 API key。提供 6 个按需加载的技能剧本（Android 应用、网站、滚动动画、动态图形视频、网页转视频、手机控制），附带模型测试器（探测可用模型并自动重试）、AGENTS.md 与 Obsidian 记忆机制。视频渲染依赖 GitHub Actions 云端完成，32 位 ARM 手机不可用，需经 SSH 远程使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Android aarch64 原生 Bun 交叉编译，Termux 无需 proot/glibc
- 17 个免费模型经 OpenRouter 预配置，零 API key
- 6 个技能剧本：apk、webdev、lets-scroll、motion-animation、web2video、phone-control
- 模型测试器探测可用模型，Smart Retry 自动重试

## 适用场景

- 在手机上生成 Android 应用与网站代码，无需 PC
- 用自然语言（支持 Banglish）制作动态图形与滚动视频
- 长期任务配合 termux-wake-lock 保持会话不中断

## 场景标签

`编码 Agent` `GUI 自动化` `视频生成` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Zyvo AI** (the `zyvo` command) is a free, open-source AI coding CLI for
> L59: zyvo ships with its own provider (**Zyvo**) pre-configured in
> L70: Skills are playbooks the agent loads on demand — just ask in plain language

## 星数曲线

```mermaid
xychart-beta
    title "zyvo9/ZYVO-AI 星数(近 3 点)"
    x-axis ["2026-11-14", "2026-12-27", "2027-01-01"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-11-14 10 → 2027-01-01 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `49fb8f31ba6c` · [字段定义](../../DATASET.md)*
