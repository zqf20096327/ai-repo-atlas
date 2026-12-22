# pierridotite/mobile-agent-testers

⭐ 5,170 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/pierridotite/mobile-agent-testers) · [官网](https://pierridotite.github.io/explore-compile-replay/) · 个人维护

**20 个 Claude Code agent 在真机模拟器上并行探索测试移动应用**

以 GitHub Actions 模板形式分发的移动应用探索性测试工具：每个 tester 是一个 Claude Code agent，绑定独立的 Android emulator 或 iOS Simulator，按人设（语言、字号、设备形态、RTL 等）以新用户方式使用被测应用，产出带编号截图的 bug 报告（流程、翻译、布局、无障碍）。支持六种用途：探索、单功能端到端、复现 bug、改进报告、版本对比、手机浏览器测网站。Android 路径可经 ECR 编译为无模型的 Maestro 回放。报告在 runner 上加密，无服务器。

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

- 20 个 agent 各带独立模拟器/模拟器在 GitHub 免费 runner 上并行运行
- 人设覆盖多语言、字号、设备形态与 RTL（如瑞典语 iPhone SE 最大字号）
- 探索路径可经 ECR 编译为 Maestro 回放流，无模型复跑（仅 Android，实验性）
- 支持任意 Anthropic 兼容模型：OpenRouter、DeepSeek、Kimi、GLM、MiniMax、Qwen 等

## 适用场景

- 发布版应用上线前用 agent 以新用户视角探索找可用性问题
- 针对指定功能写 brief 让多台设备端到端跑一遍
- 复现用户的 bug 报告或对比两个分支/构建版本
- 把 agent 发现的 bug 编译成确定性回放测试纳入回归

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L25: **In short.** Each tester is a Claude Code agent with its own Android emulator or iOS Simulator on GitHub Actions. 
> L96: Any Anthropic-compatible model works, from Claude Haiku to OpenRouter, DeepSeek, Kimi, GLM, MiniMax or Qwen; findin

## 星数曲线

```mermaid
xychart-beta
    title "pierridotite/mobile-agent-testers 星数(近 26 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 0 --> 5649
    line [377, 1472, 2290, 2501, 2604, 2700, 2808, 2952, 3118, 3405, 3512, 3661, 3845, 4000, 4226, 4318, 4368, 4420, 4464, 4646, 4755, 4943, 5000, 5042, 5079, 5170]
```

2026-11-23 377 → 2026-12-22 5,170（+4,793）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `cf353b115143` · [字段定义](../../DATASET.md)*
