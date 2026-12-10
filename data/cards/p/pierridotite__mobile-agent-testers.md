# pierridotite/mobile-agent-testers

⭐ 4,226 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/pierridotite/mobile-agent-testers) · 个人维护 · 中文 README

**用 Claude Code agent 在模拟器上探索移动应用并产出 bug 报告**

基于模板仓库的移动端自动化测试框架：每个测试者为运行于 GitHub Actions 的一个 Claude Code agent，配独立 iOS Simulator 或 Android 模拟器，以预设 persona（机型、语言、字号、方向）探索应用，输出带编号截图的 bug 报告；支持新用户体验探索、单功能端到端走查、bug 复现、改进报告、双版本对比与网站手机端测试六种用途。发现的问题可经 Explore-Compile-Replay 编译为 Maestro 流程复放为回归测试。运行于 GitHub 公共仓库免费 runner，模型费用按次计入 Claude 订阅或 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 20 个并行 agent 各自独立模拟器，GitHub 免费 runner 运行
- 发现路径可编译为 Maestro 流程，无模型复放为回归检查
- 任意 Anthropic 兼容模型可用（Haiku 到 DeepSeek/Kimi/Qwen 等）
- 单页地图仪表盘展示所有屏幕、路径与点击热图

## 适用场景

- 上线前用不同机型/语言/字号的 persona 探索应用找断流与布局问题
- 把 agent 发现的 bug 一次性固化为可复放的回归测试
- 复现用户提交的 bug 报告并给出截图证据
- 对比两个分支/构建在同一批 persona 下的表现差异

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L22: No test scripts to write. Each tester is a Claude Code agent with its own iOS
> L26: point it at) and writes a bug report with screenshots. Flutter, React Native, Expo, native Kotlin and Swift, Kotlin
> L58: Each persona explores your app like a new user and reports what gets in the way, with numbered screenshots. A run c

## 星数曲线

```mermaid
xychart-beta
    title "pierridotite/mobile-agent-testers 星数(近 18 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 0 --> 4644
    line [45, 48, 52, 377, 1472, 2290, 2501, 2604, 2700, 2808, 2952, 3118, 3405, 3512, 3661, 3845, 4000, 4226]
```

2026-11-20 45 → 2026-12-10 4,226（+4,181）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `e222a7ee7345` · [字段定义](../../DATASET.md)*
