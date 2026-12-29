# pierridotite/mobile-agent-testers

⭐ 5,488 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/pierridotite/mobile-agent-testers) · [官网](https://pierridotite.github.io/explore-compile-replay/) · 个人维护 · 中文 README

**用 Claude Code agent 在 20 台手机上并行探索测试移动应用的工具**

以 GitHub Actions 工作流形式运行 20 个 Claude Code agent，每个 agent 配备独立的 Android 模拟器或 iOS Simulator，按角色设定（不同机型、语言、字号、文字方向）探索被测应用并输出带截图的 bug 报告。覆盖探索新用户路径、端到端测试单个功能、复现 bug、版本对比、手机浏览器测网站六种用途。运行结果非确定性，官方声明不能替代支付/登录等关键 E2E 测试。提供 Maestro 流程编译回放（ECR 格式，Android 实验）与本地 dashboard。通过 GitHub 模板仓库 + setup.sh 安装，也提供 Claude Code 插件方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 20 个 agent 并行、14 种语言、多机型多字号的探索式测试
- bug 路径记录为 trace，可编译为无模型调用的 Maestro 回放（ECR，Android）
- 报告在 runner 上加密，公网日志仅显示数量与状态
- 支持任意 Anthropic 兼容模型，可换用更便宜的模型

## 适用场景

- 发布前对应用做一轮新用户视角的探索式测试
- 在多种语言/字号/机型组合下发现布局与翻译问题
- 把 agent 发现的 bug 路径固化为可回放的回归测试
- 对比两个分支或构建在相同 persona 下的表现

## 场景标签

`GUI 自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **20 AI testers on 20 different phones, in parallel, on GitHub's free runners.**
> L25: **In short.** Each tester is a Claude Code agent with its own Android emulator or iOS Simulator on GitHub Actions. 

## 星数曲线

```mermaid
xychart-beta
    title "pierridotite/mobile-agent-testers 星数(近 27 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 2540 --> 5756
    line [2808, 2952, 3118, 3405, 3512, 3661, 3845, 4000, 4226, 4318, 4368, 4420, 4464, 4646, 4755, 4943, 5000, 5042, 5079, 5170, 5229, 5278, 5352, 5405, 5445, 5488, 5488]
```

2026-11-30 2,808 → 2026-12-29 5,488（+2,680）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e534cb7c5c2d` · [字段定义](../../DATASET.md)*
