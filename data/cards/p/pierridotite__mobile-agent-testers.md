# pierridotite/mobile-agent-testers

⭐ 5,352 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/pierridotite/mobile-agent-testers) · [官网](https://pierridotite.github.io/explore-compile-replay/) · 个人维护 · 中文 README

**用 20 个 Claude Code 代理并行探索移动 App 并产出 bug 报告**

基于 GitHub Actions 的移动应用 AI 测试框架：每个测试者是一个 Claude Code 代理，各占一台 Android 模拟器或 iOS Simulator，扮演不同 persona（语言、机型、字号、RTL 等）像新用户一样探索被测应用，输出带截图的 bug 报告，报告在 runner 上加密保存。支持探索、指定功能端到端、复现 bug、改进报告、版本对比、手机浏览器测网站六种用途。Android 路径可编译为 Maestro 回放流。作者声明不能替代支付/登录等 E2E 测试，结果非确定性，需人工分诊。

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

- 20 个代理在 20 台设备并行探索，输出带截图的 bug 报告
- 六种用途：探索/端到端功能/复现 bug/改进报告/版本对比/手机浏览器测站
- Android 路径按 ECR 格式编译为 Maestro 回放流，无需模型
- 支持 Anthropic 兼容的多种模型（OpenRouter/DeepSeek/Kimi/Qwen 等）

## 适用场景

- 发版前让 AI persona 探索我的 App，找出没人想到的破流程和布局问题
- 为关键功能写 brief，让多台设备端到端跑一遍并复现用户报的 bug
- 把确认的 bug 编译成无模型回放的 Maestro 测试纳入流程

## 场景标签

`编码 Agent` `GUI 自动化` `模型评测` · 领域:效率与自动化

## 证据(README 行号)

> L25: **In short.** Each tester is a Claude Code agent with its own Android emulator or iOS Simulator on GitHub Actions. 
> L69: The app under test is treated as untrusted. Each agent can only use the tools of its brief (`adb` on its own dispos
> L96: Any Anthropic-compatible model works, from Claude Haiku to OpenRouter, DeepSeek, Kimi, GLM, MiniMax or Qwen; findin

## 星数曲线

```mermaid
xychart-beta
    title "pierridotite/mobile-agent-testers 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 1984 --> 5658
    line [2290, 2501, 2604, 2700, 2808, 2952, 3118, 3405, 3512, 3661, 3845, 4000, 4226, 4318, 4368, 4420, 4464, 4646, 4755, 4943, 5000, 5042, 5079, 5170, 5229, 5278, 5352]
```

2026-11-26 2,290 → 2026-12-25 5,352（+3,062）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `dfabaec87336` · [字段定义](../../DATASET.md)*
