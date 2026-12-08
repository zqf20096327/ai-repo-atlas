# pierridotite/mobile-agent-testers

⭐ 3,845 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/pierridotite/mobile-agent-testers) · 个人维护

**在 GitHub Actions 上并行运行 20 个 Claude Code agent 测试移动应用**

以 GitHub Actions 模板仓库形式分发：每个测试者是一个 Claude Code agent，绑定一个 iOS Simulator 或 Android emulator，扮演特定 persona（机型、语言、字号、RTL 等）探索被测应用，产出带编号截图的 bug 报告，并提供屏幕路径地图 dashboard 与 Explore-Compile-Replay 回放机制（把发现的 bug 路径编译为 Maestro 流程，无模型复放）。模型用量按 phone 计费，支持 Anthropic 兼容模型；目前回放仅限 Android，ECR 为早期草稿格式。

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

- 20 台并行设备（10 Android 模拟器 + 10 iOS 模拟器）跑在 GitHub 免费公共仓库 runner 上
- 6 种用途：新用户探索、单功能端到端、复现 bug 报告、改进报告、双版本对比、手机浏览器测网站
- Explore-Compile-Replay：把 agent 路径编译为 Maestro 流程做无模型回放
- 屏幕地图 dashboard 可本地运行，数据不出本机

## 适用场景

- 发布前让多设备 AI persona 探索式找崩溃流程、翻译和布局问题
- 用不同机型、语言、大字号组合测试无障碍适配
- 复现用户提交的 bug 报告并留下可回放的测试路径
- 对比两个分支或构建版本的表现差异

## 场景标签

`编码 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L23: No test scripts to write. Each tester is a Claude Code agent with its own iOS
> L30: GitHub's runners are free for public repos. You only pay for the model, with your
> L72: Any Anthropic-compatible model works, from Claude Haiku to OpenRouter, DeepSeek, Kimi, GLM, MiniMax or Qwen; findin

## 星数曲线

```mermaid
xychart-beta
    title "pierridotite/mobile-agent-testers 星数(近 17 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 0 --> 4225
    line [45, 48, 52, 377, 1472, 2290, 2501, 2604, 2700, 2808, 2952, 3118, 3405, 3512, 3661, 3845, 3845]
```

2026-11-20 45 → 2026-12-08 3,845（+3,800）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `9324294b2824` · [字段定义](../../DATASET.md)*
