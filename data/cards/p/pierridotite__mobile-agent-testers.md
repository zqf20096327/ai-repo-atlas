# pierridotite/mobile-agent-testers

⭐ 4,943 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/pierridotite/mobile-agent-testers) · 个人维护 · 中文 README

**用 20 个 Claude Code agent 在 20 台手机上并行探索测试移动应用**

一个 Claude Code 插件/模板仓库：在 GitHub Actions 免费.runner 上并行运行 20 个 AI 测试 agent，各自驱动一台 iOS Simulator 或 Android 模拟器，以不同 persona（语言、字号、右到左布局等）像新用户一样操作目标应用，产出带截图的 bug 报告，覆盖流程、翻译、布局与无障碍问题。支持 Flutter、React Native、Expo、原生 Kotlin/Swift 等框架；发现的路径可编译为 Maestro 流（ECR 格式，Android）用于确定性回放。仅支持公开仓库免费 runner，模型费用由 Claude 订阅或 API key 承担。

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

- 20 个 agent 并行运行在 10 台 Android 模拟器与 10 台 iOS Simulator 上
- 六种用途：新用户探索、单功能端到端、复现 bug、改进报告、版本对比、手机浏览器测网站
- 发现的探索路径可编译为 Maestro 流程（ECR 格式，Android）实现无模型回放
- 任何 Anthropic 兼容模型可用，包括 OpenRouter、DeepSeek、Kimi、GLM、Qwen 等

## 适用场景

- 发布前用多语言多设备 persona 探索式测试移动 App
- 按指定功能让多个 agent 端到端走查关键流程
- 把 agent 发现的 bug 路径转成可回放的确定性测试
- 在手机浏览器 persona 下测试网页/移动 Web 应用

## 场景标签

`编码 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **20 AI testers on 20 different phones, in parallel, on GitHub's free runners.**
> L27: No test scripts to write. Each tester is a Claude Code agent with its own iOS
> L63: Each persona explores your app like a new user and reports what gets in the way, with numbered screenshots. A run c

## 星数曲线

```mermaid
xychart-beta
    title "pierridotite/mobile-agent-testers 星数(近 25 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 0 --> 5432
    line [45, 48, 52, 377, 1472, 2290, 2501, 2604, 2700, 2808, 2952, 3118, 3405, 3512, 3661, 3845, 4000, 4226, 4318, 4368, 4420, 4464, 4646, 4755, 4943]
```

2026-11-20 45 → 2026-12-18 4,943（+4,898）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `4179a361d008` · [字段定义](../../DATASET.md)*
