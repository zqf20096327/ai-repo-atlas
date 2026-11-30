# ggoggam/vitre

⭐ 59 · Kotlin · MIT · 推送 2026-11-25 · [GitHub](https://github.com/ggoggam/vitre) · [官网](https://javadoc.io/doc/dev.ggoggam.vitre/vitre-core/latest/index.html) · 个人维护

**Kotlin 多平台的内嵌 WebView 自动化库，可经 MCP 供 agent 调用**

以声明式步骤列表描述页面操作（导航、等待、点击、输入、抽取、快照、JS 求值、双向消息），由 WorkflowEngine 在 Android/iOS/桌面三端的内嵌 WebView 中执行。同一套步骤语义提供四种形态：Kotlin DSL、Compose 组件、MCP 工具与 Koog 工具，后两者供 LLM agent 使用。支持 CSS/XXPath/快照句柄三种元素寻址、车道池并行驱动最多四个站点、类型化消息桥与 Cookie 读写。Web 平台明确不在支持范围；桌面端要求带 JCEF 的 JetBrains Runtime。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 声明式步骤词汇（Navigate/WaitFor/Click/ExtractRows/If/ForEach 等），经 WorkflowEngine 顺序执行
- vitre-mcp 将全部步骤暴露为 MCP 工具，vitre-koog 暴露为 Koog 工具，共享同一语义
- 车道池支持并行驱动多个站点，每车道一个 WebView
- 类型化双向 postMessage 桥与含 HttpOnly 的 Cookie 读写

## 适用场景

- 在移动/桌面应用内读取、填表、抽取非自有网页内容
- 为页面编写可复用的多步骤抓取/交互流程
- 让 LLM agent 通过 MCP 工具操作应用内嵌的 WebView
- 混合应用中通过消息桥与自有页面通信

## 场景标签

`网页抓取` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **WebView automation for Kotlin Multiplatform.** Describe what you want done to a page as a list of
> L19: The same vocabulary is available four ways: as the Kotlin DSL above, as a Compose composable you
> L57: - `vitre-mcp` exposes the whole vocabulary as MCP tools over an in-process transport, and

## 星数曲线

```mermaid
xychart-beta
    title "ggoggam/vitre 星数(近 11 点)"
    x-axis ["2026-10-28", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-28", "2026-11-30"]
    y-axis "stars" 53 --> 113
    line [108, 106, 108, 73, 67, 62, 60, 59, 58, 59, 59]
```

2026-10-28 108 → 2026-11-30 59（-49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `d91c9d0601a1` · [字段定义](../../DATASET.md)*
