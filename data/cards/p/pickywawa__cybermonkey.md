# pickywawa/cybermonkey

⭐ 3 · TypeScript · MIT · 推送 2026-11-05 · [GitHub](https://github.com/pickywawa/cybermonkey) · [官网](https://pickywawa.github.io/cybermonkey/) · 个人维护

**移动端 QA 桌面工作台：创建、录制、回放 Android/iOS 测试场景**

基于 Electron 的开源桌面应用，用于创建、录制与回放 Android 与 iOS 测试场景：可手动录制并让 AI 推断步骤、在实时镜像上手工搭建、或从 Squash TM/TestRail/Gherkin 等导入用例。内置 MCP 服务器（45 个工具）、CLI 无界面运行并返回退出码供 CI/CD 使用，支持中断处理、selector 自修复、不稳定步骤标记、失败视频/日志诊断，并可将结果回写 TestRail、Jira、GitHub 工单。macOS（Apple Silicon）与 Windows x64 提供安装包，Linux/Intel Mac 需源码构建；Windows 不支持 iOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 录制/手工/导入/AI 探索四种建测方式，Ambiguous tap 由 AI 判定
- 内置 MCP 服务器（45 个工具，本地 token 保护），供外部 AI 调用
- CLI 无界面运行，退出码区分应用故障与基础设施故障
- 集成 BrowserStack/Sauce Labs/AWS Device Farm 云设备与自建 Appium 服务器

## 适用场景

- 为 Android/iOS 应用搭建可复放的回归测试场景
- 在 Jenkins/GitHub Actions/GitLab CI 中接真机跑测试并出报告
- 用云设备农场在非本机手机上执行测试
- 把测试失败自动生成 Jira/GitHub 工单并通知 Slack/Teams

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L4:  An open-source desktop workspace to create, record and replay Android &amp; iOS test scenarios — with AI.
> L26: |**Describe a journey**: Claude Code, Codex or GitHub Copilot explore your real devices; you review the synthesis b
> L40: |**Rich steps**|Tap, **long press**, **double tap**, swipe, **scroll until a component is visible**, launch / relau

## 星数曲线

```mermaid
xychart-beta
    title "pickywawa/cybermonkey 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-20"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-19 3 → 2026-12-20 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f7611deccac5` · [字段定义](../../DATASET.md)*
