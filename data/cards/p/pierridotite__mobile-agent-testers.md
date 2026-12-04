# pierridotite/mobile-agent-testers

⭐ 3,405 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/pierridotite/mobile-agent-testers) · 个人维护

**20 个 Claude Code 代理在模拟器上并行探索移动应用找 bug**

在 GitHub Actions 免费公共 runner 上并行运行的移动应用 AI 测试工具：每个测试者是一个带独立 iOS Simulator 或 Android 模拟器的 Claude Code 代理，按人设（语言、机型、字号、RTL 等）像新用户一样探索应用，输出带编号截图的 bug 报告。支持探索、单功能端到端、复现 bug 报告、改进报告、两版本对比、手机浏览器测网站六种用途；发现的问题可编译为 Maestro 流程回放（ECR 格式，仅 Android，早期草案）。提供 dashboard 可视化路径与热图，本地运行不上传结果。模型费用约 $0.15–0.55/台，按 Claude 订阅或 API key 计费。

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

- 20 个代理并行，各自带独立模拟器，在 GitHub 免费 runner 上运行
- 按人设探索应用（语言/机型/字号/RTL），报告流程、翻译、布局与无障碍问题
- 发现的 bug 路径可编译为 Maestro 流程离线回放（Explore-Compile-Replay）
- 单页面路径地图与热图 dashboard，本地运行结果不出机器

## 适用场景

- 不写测试脚本，让代理像新用户一样探索 App 找断流程和布局 bug
- 复现用户提交的 bug 报告并附截图
- 同一批人设对比两个分支/构建的版本差异
- 在不同语言与字号人设下做翻译与无障碍检查

## 场景标签

`编码 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L23: No test scripts to write. Each tester is a Claude Code agent with its own iOS
> L59: Each persona explores your app like a new user and reports what gets in the way, with numbered screenshots. A run c

## 星数曲线

```mermaid
xychart-beta
    title "pierridotite/mobile-agent-testers 星数(近 13 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 0 --> 3741
    line [45, 48, 52, 377, 1472, 2290, 2501, 2604, 2700, 2808, 2952, 3118, 3405]
```

2026-11-20 45 → 2026-12-04 3,405（+3,360）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `3c9718c129c2` · [字段定义](../../DATASET.md)*
