# dotnet/maui-labs

⭐ 254 · C# · MIT · 推送 2027-01-01 · [GitHub](https://github.com/dotnet/maui-labs) · [官网](https://dot.net/maui) · 组织维护

**.NET MAUI 实验性工具与扩展包集合，供开发者构建跨平台应用**

微软维护的 .NET MAUI 实验性预发布项目仓库，托管多个可独立发布的产品：maui CLI（环境诊断、Android SDK/JDK 管理、模拟器管理、应用自动化）、Comet MVU UI 框架、DevFlow 测试调试与自动化工具集（含 MCP server）、Linux GTK4/macOS AppKit/WPF 等平台后端、浏览器 Essentials 实现、设备端 AI API（Essentials.AI）与测试生命周期支持。所有包均为实验性质，API 可能随版本变更，不在 .NET MAUI 支持政策覆盖范围内。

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

- maui CLI 提供环境诊断、Android SDK/JDK 管理、模拟器与设备管理
- DevFlow 提供应用自动化、视觉树检查、截图、网络监控与 MCP server
- Essentials.AI 提供设备端聊天补全、嵌入与工具调用 API（Apple Intelligence/Windows AI/Gemini Nano）
- 提供 Linux GTK4、macOS AppKit、WPF 等替代平台后端

## 适用场景

- 为 MAUI 项目配置开发环境并管理 Android 模拟器与设备
- 对 MAUI 及原生 .NET 移动应用做自动化测试与运行时调试
- 让 MAUI 应用运行在 Linux、原生 macOS AppKit 或 WPF 桌面
- 在 MAUI 应用中接入设备端 AI 聊天与嵌入能力

## 场景标签

 · 领域:软件开发工具/跨平台框架

## 证据(README 行号)

> L3: Experimental packages and tooling for .NET MAUI. This repository hosts pre-release projects that are in active devel
> L13: |Cli|`maui` global tool for environment diagnostics, device management, Apple/Android setup, app automation, and ra
> L22: |Essentials.AI|On-device AI APIs for chat completion, embeddings, and tool calling in MAUI apps.|
> L79: - **MCP server** for AI agent integration (via `maui devflow mcp`)

## 星数曲线

```mermaid
xychart-beta
    title "dotnet/maui-labs 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-26", "2026-12-30", "2027-01-02"]
    y-axis "stars" 243 --> 255
    line [244, 245, 246, 248, 249, 250, 251, 252, 253, 254, 254]
```

2026-12-04 244 → 2027-01-02 254（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `78c52f9caab8` · [字段定义](../../DATASET.md)*
