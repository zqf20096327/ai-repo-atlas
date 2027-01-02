# rshankras/SwiftShip

⭐ 17 · Shell · 推送 2026-12-17 · [GitHub](https://github.com/rshankras/SwiftShip) · 个人维护

**基于 Claude Code 的 iOS/macOS 规格驱动开发工作流**

以 Markdown 指令文件与斜杠命令构成的 Claude Code 插件：通过 /apple:* 命令序列（55 条）覆盖从创意验证、规格编写、路线图、构建、测试到 App Store 提交的流程，用 .planning/ 文件夹跨会话保存决策与进度，并为 SwiftUI、内购、iCloud 等环节引入专职 agent。可选连接 App Store Connect 推送元数据与 TestFlight 设置，操作前预览确认。非可编译程序，需在 Mac 上配合 Claude Code 与 Xcode 安装，支持插件或脚本两种安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 55 条 /apple:* 命令覆盖创意验证到上架全流程
- .planning/ 文件夹跨会话保存规格、路线图与决策
- Given/When/Then 检查与植入 bug 验证机制
- 可选 App Store Connect 自动化（预览确认后执行）

## 适用场景

- 从零开始用 Claude Code 开发并提交一款 iOS/macOS 应用
- 为已有代码库生成阶段性功能加修复的发布计划
- 把应用元数据与 TestFlight 配置推送到 App Store Connect

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Spec-driven development for iOS & macOS apps, run entirely through Claude Code.**
> L21: > **Important:** SwiftShip is *not* an app and *not* a program you compile. It's a set of carefully‑written instruc
> L59: SwiftShip needs **Claude Code** and **Xcode + the Swift toolchain** on your Mac. The companion "manuals" library it

## 星数曲线

```mermaid
xychart-beta
    title "rshankras/SwiftShip 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-30", "2027-01-02"]
    y-axis "stars" 12 --> 18
    line [13, 15, 17, 17]
```

2026-12-04 13 → 2027-01-02 17（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `fa0339e0fe00` · [字段定义](../../DATASET.md)*
