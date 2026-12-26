# ZSeven-W/dsh-xcode

⭐ 3 · TypeScript · MIT · 推送 2026-11-10 · [GitHub](https://github.com/ZSeven-W/dsh-xcode) · [官网](https://www.npmjs.com/package/@zseven-w/dsh-xcode) · 个人维护 · 中文 README

**把 Xcode 官方 MCP 桥接入 DeepSeek Harness 的插件，服务 iOS/macOS 开发者**

封装 Apple Xcode 26.3 起内置的官方 MCP 桥（xcrun mcpbridge）与内置 Apple Skills，以 DeepSeek Harness 插件形式注册 8 个工具：单文件编译器诊断、SwiftUI #Preview 原生渲染、热增量构建与测试、本地 Apple 文档语义搜索、原始工具透传调用，并带右侧栏 Workbench 面板。解决直接接入桥接时的 structuredContent 不匹配、进程生命周期管理、上下文膨胀三类问题。需 macOS、Xcode 26.3+、Node.js 与 DSH 0.2.1-rc.5+，也可作为独立 stdio MCP server 配合其他编码代理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个工具：诊断、构建测试、预览渲染、文档搜索、skills 同步、原始工具透传等
- 自动修补 Xcode 26 的 structuredContent 缺失与多窗口 tabIdentifier 路由
- 本地 XPC 传输，无网络监听，启动子进程前清洗含密钥类环境变量
- 与 dsh-ios 通过进程内 Symbol 零耦合互相发现并智能路由

## 适用场景

- 在 DeepSeek Harness 对话中让代理读取 Swift 编译错误并重构代码
- 渲染 SwiftUI #Preview 快照并让多模态模型检查布局
- 搜索本地 Apple 文档与 WWDC 记录后运行 XCTest/Swift Testing 测试
- 在 Codex / Claude Code 等代理中以独立 MCP server 方式使用 Xcode 工具

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L26: `DSH Xcode` wraps Apple's official bridge into a zero-dependency, native DeepSeek Harness plugin with an integrated
> L41: All 8 tools register on every host, auto-resolve `tabIdentifier` from the active workspace when omitted, and degrad
> L95: `dsh-xcode` also ships a standalone zero-dependency MCP stdio server + native Codex &amp; Claude Code plugin manife

## 星数曲线

```mermaid
xychart-beta
    title "ZSeven-W/dsh-xcode 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `44073961faf6` · [字段定义](../../DATASET.md)*
