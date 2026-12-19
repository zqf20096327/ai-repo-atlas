# pierridotite/mobile-agent-testers

⭐ 5,000 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/pierridotite/mobile-agent-testers) · 个人维护 · 中文 README

**20 个 Claude Code agent 并行实测你的移动应用并报告 bug**

基于 ECR（Explore-Compile-Replay）的移动应用探索性测试工具：每个 tester 是一个带独立 iOS Simulator 或 Android 模拟器的 Claude Code agent，在 GitHub Actions 免费运行器上按人设（语言、字号、机型、RTL）并行使用你的应用，产出带截图的 bug 报告，覆盖流程、翻译、布局与无障碍问题。六种用途：新用户探索、端到端走功能、复现 bug、改进报告、版本对比、网页真机测试。发现的路径可编译为 Maestro 流程并复放为确定性测试。运行 GitHub 免费额度，模型费用约每台 $0.15–$0.55。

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

- 20 台设备并行探索，覆盖 Flutter/React Native/Expo/原生 Kotlin/Swift 等框架
- 6 种运行用途：探索、端到端走功能、复现 bug、改进报告、版本对比、真机测网页
- bug 路径经 ECR 编译为 Maestro 流程，无模型复放并判定 bug/fixed（Android）
- 仪表盘将所有屏幕与点击热图映射为一张图，本地运行数据不出机器

## 适用场景

- 发布前让多语言、多机型人设并行实测我的 app 并拿到 bug 清单
- 让 AI 复现某条用户反馈的 bug 并给出截图证据
- 对比两个分支/构建版本的体验差异
- 把探索路径固化为可复放的回归测试

## 场景标签

`编码 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L29: No test scripts to write. Each tester is a Claude Code agent with its own iOS
> L78: Any Anthropic-compatible model works, from Claude Haiku to OpenRouter, DeepSeek, Kimi, GLM, MiniMax or Qwen; findin

## 星数曲线

```mermaid
xychart-beta
    title "pierridotite/mobile-agent-testers 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 0 --> 5495
    line [45, 48, 52, 377, 1472, 2290, 2501, 2604, 2700, 2808, 2952, 3118, 3405, 3512, 3661, 3845, 4000, 4226, 4318, 4368, 4420, 4464, 4646, 4755, 4943, 5000]
```

2026-11-20 45 → 2026-12-19 5,000（+4,955）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d63988d2feb1` · [字段定义](../../DATASET.md)*
