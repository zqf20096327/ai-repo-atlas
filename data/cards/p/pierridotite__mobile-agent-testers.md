# pierridotite/mobile-agent-testers

⭐ 5,042 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/pierridotite/mobile-agent-testers) · [官网](https://pierridotite.github.io/explore-compile-replay/) · 个人维护 · 中文 README

**让 20 个 Claude Code agent 在 20 台手机上并行实测移动应用**

以 GitHub Actions 模板仓库的形式提供：每个测试者是一个 Claude Code agent，绑定一台独立的 Android 模拟器或 iOS 模拟器，按 persona（机型、语言、字号、方向）像新用户一样探索被测应用，输出带截图的 bug 报告；报告在 runner 上用公钥加密。支持探索、走通单功能、复现 bug 报告、改进报告、版本对比、网页测试六种用途；Android 路径可按 ECR 格式编译为无模型的 Maestro 回放测试。覆盖 Flutter、React Native、Expo、原生 Kotlin/Swift 等。声明结果非确定性，不能替代支付/登录等 E2E 测试。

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

- 20 个 agent 各占一台模拟器/Simulator，在 GitHub 免费 runner 上并行运行
- persona 覆盖机型、14 种语言、字号缩放、RTL 等布局与无障碍场景
- Android agent 路径可编译为 ECR/Maestro 无模型确定性回放
- 浏览器内的屏幕地图 dashboard，可在本机查看每台设备的路径与热图

## 适用场景

- 发布前让 AI 测试者像新用户一样探索我的 app 并收集 bug 报告
- 针对大字号/多语言/RTL 等场景发现翻译、布局与无障碍问题
- 把确认的 bug 编译成可回放的 Maestro 测试纳入回归
- 对比两个分支或构建上相同 persona 的表现差异

## 场景标签

`编码 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L25: **In short.** Each tester is a Claude Code agent with its own Android emulator or iOS Simulator on GitHub Actions. 
> L96: Any Anthropic-compatible model works, from Claude Haiku to OpenRouter, DeepSeek, Kimi, GLM, MiniMax or Qwen; findin

## 星数曲线

```mermaid
xychart-beta
    title "pierridotite/mobile-agent-testers 星数(近 26 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 0 --> 5541
    line [48, 52, 377, 1472, 2290, 2501, 2604, 2700, 2808, 2952, 3118, 3405, 3512, 3661, 3845, 4000, 4226, 4318, 4368, 4420, 4464, 4646, 4755, 4943, 5000, 5042]
```

2026-11-21 48 → 2026-12-20 5,042（+4,994）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `dd241da7dea3` · [字段定义](../../DATASET.md)*
