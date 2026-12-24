# pierridotite/mobile-agent-testers

⭐ 5,352 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/pierridotite/mobile-agent-testers) · [官网](https://pierridotite.github.io/explore-compile-replay/) · 个人维护

**用 20 个 Claude agent 在 20 台手机上并行探索测试移动 App**

以 GitHub Actions 模板仓库形式分发的移动 App 探索式测试工具：每个 tester 是一个 Claude Code agent，绑定一台 Android 模拟器或 iOS Simulator，按人设（语言、字号、设备形态）像新用户一样使用被测 App，输出带截图的 bug 报告。支持六种用途：新用户探索、单功能端到端、复现 bug 报告、改进报告、双版本对比、手机浏览器测网站。Android 路径可经 ECR 格式编译为无模型回放的 Maestro 流程。作者注明非确定性、不能替代支付/登录等 E2E 测试。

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

- 20 个 agent 并行跑在 GitHub 免费runner 上，10 Android + 10 iOS、14 种语言
- 六种测试用途：探索、单功能端到端、复现 bug、改进报告、版本对比、测网站
- 带热力图与屏幕地图的仪表盘，本地运行结果不外传
- ECR 路径编译为无模型回放的 Maestro 流程（Android）

## 适用场景

- 发布前按人设探索我的 App，找破损流程、翻译和布局问题
- 复现用户提交的 bug 报告并附截图
- 对比两个分支/构建上同一批人设的表现
- 把 agent 发现的 bug 固化成可回放的自动化检查

## 场景标签

`编码 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L25: **In short.** Each tester is a Claude Code agent with its own Android emulator or iOS Simulator on GitHub Actions. 
> L96: Any Anthropic-compatible model works, from Claude Haiku to OpenRouter, DeepSeek, Kimi, GLM, MiniMax or Qwen; findin

## 星数曲线

```mermaid
xychart-beta
    title "pierridotite/mobile-agent-testers 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1092 --> 5658
    line [1472, 2290, 2501, 2604, 2700, 2808, 2952, 3118, 3405, 3512, 3661, 3845, 4000, 4226, 4318, 4368, 4420, 4464, 4646, 4755, 4943, 5000, 5042, 5079, 5170, 5229, 5278]
```

2026-11-25 1,472 → 2026-12-24 5,278（+3,806）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `52377ad9d12c` · [字段定义](../../DATASET.md)*
