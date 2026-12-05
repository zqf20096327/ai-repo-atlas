# pierridotite/mobile-agent-testers

⭐ 3,512 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/pierridotite/mobile-agent-testers) · 个人维护 · 中文 README

**让 20 个 Claude Code agent 在免费 CI 上并行测试手机 App**

以 GitHub Actions 模板仓库形式提供的移动应用 AI 测试方案：每个测试者是一个绑定独立 iOS Simulator 或 Android 模拟器的 Claude Code agent，按角色设定（设备、语言、字号、RTL）以新用户方式探索 App，输出带编号截图的 bug 报告。六种用途包括端到端走查功能、复现 bug、改进建议、双版本对比、手机上测网站。Android 路径可将 agent 轨迹编译为 Maestro 流并回放。运行成本为模型调用费用，支持 Anthropic 兼容的多种模型。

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

- 每个 agent 配独立模拟器，20 台设备并行跑在 GitHub 免费 runner 上
- 角色化探索：语言、字号、RTL 等无障碍场景自动覆盖
- agent 发现 bug 的路径可编译为 Maestro 流并离线回放复检
- 屏幕地图仪表盘展示每台设备的路径与点击热图

## 适用场景

- 无脚本地为移动 App 做探索性 UI 测试并产出截图 bug 报告
- 验证不同语言、字号、设备形态下的翻译与布局问题
- 用 agent 轨迹回放把新发现的 bug 固化为回归检查

## 场景标签

`编码 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L23: No test scripts to write. Each tester is a Claude Code agent with its own iOS
> L59: Each persona explores your app like a new user and reports what gets in the way, with numbered screenshots. A run c

## 星数曲线

```mermaid
xychart-beta
    title "pierridotite/mobile-agent-testers 星数(近 14 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 0 --> 3858
    line [45, 48, 52, 377, 1472, 2290, 2501, 2604, 2700, 2808, 2952, 3118, 3405, 3512]
```

2026-11-20 45 → 2026-12-05 3,512（+3,467）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `a282e1ee2f52` · [字段定义](../../DATASET.md)*
