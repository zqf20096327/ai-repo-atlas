# dotnet/maui-labs

⭐ 248 · C# · MIT · 推送 2026-12-10 · [GitHub](https://github.com/dotnet/maui-labs) · [官网](https://dot.net/maui) · 组织维护

**面向 .NET MAUI 开发者的实验性工具与扩展包集合**

微软维护的 .NET MAUI 实验性预发布项目仓库，托管多个可独立发布的产品：maui CLI（环境诊断、设备管理、应用自动化）、Comet MVU UI 框架、DevFlow 测试自动化调试工具包、AI Extensions 源生成工具绑定、Linux GTK4/macOS AppKit/WPF 三个平台后端、Essentials.AI 端侧 AI API、AppProjectReference 构建包与 MAUI Testing 测试框架。仓库同时作为 .NET MAUI 开发 agent skills 的市场。所有包均声明为实验性质，API 可能在版本间变更，不在 .NET MAUI 支持政策覆盖范围内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- maui CLI 提供环境诊断、Android SDK/JDK 管理、模拟器管理与应用自动化
- DevFlow 提供 UI 检查、截图、网络监控、性能分析及面向 AI agent 的 MCP server
- Essentials.AI 通过 Microsoft.Extensions.AI 提供 Apple Intelligence/Windows AI/Gemini Nano 端侧聊天、嵌入与工具调用
- 提供 Linux GTK4、macOS AppKit、WPF 三个额外平台后端

## 适用场景

- 为 MAUI 应用搭建与管理开发环境（SDK、模拟器、Xcode）
- 对 MAUI 或纯 .NET 移动/桌面应用做 UI 自动化测试与调试
- 在 MAUI 应用中接入端侧 AI 聊天与嵌入能力
- 在 Linux 或非 Catalyst 路径上运行 MAUI 应用

## 场景标签

 · 领域:移动/桌面应用开发工具

## 证据(README 行号)

> L1: # .NET MAUI Labs
> L21: |Essentials.AI|On-device AI APIs for chat completion, embeddings, and tool calling in MAUI apps.|
> L34: - **DevFlow app automation** (`maui devflow`) — visual tree inspection, element interaction, screenshots, WebView/C

## 星数曲线

```mermaid
xychart-beta
    title "dotnet/maui-labs 星数(近 12 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-30", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 236 --> 249
    line [237, 238, 239, 240, 242, 243, 244, 243, 244, 245, 246, 248]
```

2026-11-11 237 → 2026-12-10 248（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `261ce2119d3a` · [字段定义](../../DATASET.md)*
