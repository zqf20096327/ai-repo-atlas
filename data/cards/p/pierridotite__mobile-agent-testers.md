# pierridotite/mobile-agent-testers

⭐ 4,368 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/pierridotite/mobile-agent-testers) · 个人维护 · 中文 README

**用 20 个 Claude Code agent 在 20 台手机上并行测试移动应用**

以 GitHub Actions 模板形式分发的移动应用自动化测试工具：每个测试者为独立 Claude Code agent，绑定一台 iOS Simulator 或 Android 模拟器，按预设画像（语言、字号、设备形态）探索应用并输出带截图的缺陷报告，覆盖流程、翻译、布局与无障碍问题。支持探索、指定功能走查、复现缺陷报告、改进报告、双版本对比、手机端网页测试六种用途。发现路径可经 Explore-Compile-Replay 编译为 Maestro 流程离线重放。运行于 GitHub 免费公共 runner，模型费用按 Claude 订阅或 API key 计费。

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

- 20 个 agent 在 GitHub Actions 免费公共 runner 上并行测试
- 按画像（语言/字号/设备）探索应用并输出带编号截图的缺陷报告
- 发现路径可编译为 Maestro 流程，无需模型离线重放
- 支持 Anthropic 兼容模型（OpenRouter、DeepSeek、Kimi、GLM、Qwen 等）

## 适用场景

- 发版前让多画像 AI 测试者探索应用发现可用性缺陷
- 复现用户提交的缺陷报告并附截图
- 对比两个分支或构建版本的体验差异
- 将 AI 发现的缺陷路径固化为可重放的回归测试

## 场景标签

`编码 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **20 AI testers on 20 different phones, in parallel, on GitHub's free runners.**
> L23: No test scripts to write. Each tester is a Claude Code agent with its own iOS

## 星数曲线

```mermaid
xychart-beta
    title "pierridotite/mobile-agent-testers 星数(近 19 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 0 --> 4745
    line [45, 48, 52, 377, 1472, 2290, 2501, 2604, 2700, 2808, 2952, 3118, 3405, 3512, 3661, 3845, 4000, 4226, 4318]
```

2026-11-20 45 → 2026-12-12 4,318（+4,273）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `cd5ce602725a` · [字段定义](../../DATASET.md)*
