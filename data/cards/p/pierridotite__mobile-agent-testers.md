# pierridotite/mobile-agent-testers

⭐ 4,464 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/pierridotite/mobile-agent-testers) · 个人维护

**在 GitHub Actions 上用 20 个 Claude Code agent 并行众测移动 App**

以 Claude Code 插件/模板仓库形式提供的移动应用 AI 测试方案：每个测试者是一个 Claude Code agent，运行在各自的 iOS Simulator 或 Android emulator（GitHub Actions runner）上，扮演 persona（不同机型、语言、字号、RTL）探索应用并产出带截图的 bug 报告，覆盖功能流程、翻译、布局与无障碍问题。支持六种用途：新用户探索、端到端走查功能、复现 bug 报告、改进报告、版本对比、在手机浏览器测网站。发现 bug 的路径以 ECR 格式编译为 Maestro 流程，可无模型回放。公共仓库 runner 免费，模型费用约 $0.15–$0.55/台。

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

- 20 个 agent 在 20 台手机上并行探索，生成带截图的编号 bug 报告
- 发现 bug 的探索路径可编译为 Maestro 流程并无模型回放（ECR 格式）
- 支持任意 Anthropic 兼容模型（Haiku/OpenRouter/DeepSeek/Kimi/Qwen 等）
- 自带仪表盘脚本，将所有 agent 到达的屏幕与路径可视化

## 适用场景

- 为 iOS/Android 应用做无脚本探索式测试并收集 bug 报告
- 验证翻译、布局和无障碍问题（不同语言/字号/机型的 persona）
- 复现用户提交的 bug 报告并留存回放路径
- 对比两个分支/构建版本的表现差异

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L26: No test scripts to write. Each tester is a Claude Code agent with its own iOS
> L33: GitHub's runners are free for public repos. You only pay for the model, with your
> L75: Any Anthropic-compatible model works, from Claude Haiku to OpenRouter, DeepSeek, Kimi, GLM, MiniMax or Qwen; findin

## 星数曲线

```mermaid
xychart-beta
    title "pierridotite/mobile-agent-testers 星数(近 22 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 0 --> 4905
    line [45, 48, 52, 377, 1472, 2290, 2501, 2604, 2700, 2808, 2952, 3118, 3405, 3512, 3661, 3845, 4000, 4226, 4318, 4368, 4420, 4464]
```

2026-11-20 45 → 2026-12-15 4,464（+4,419）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `e41df2ef1677` · [字段定义](../../DATASET.md)*
