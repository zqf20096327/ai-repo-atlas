# dotnet/maui-labs

⭐ 249 · C# · MIT · 推送 2026-12-11 · [GitHub](https://github.com/dotnet/maui-labs) · [官网](https://dot.net/maui) · 组织维护

**.NET MAUI 实验性工具与扩展包集合，服务跨平台应用开发者**

微软维护的 .NET MAUI 实验性预发布项目仓库，托管多个独立交付的组件：`maui` CLI（环境诊断、Android/iOS 模拟器与 SDK 管理、应用自动化）、Comet MVU UI 框架、DevFlow 测试调试自动化工具包、Linux GTK4/macOS AppKit/WPF 等平台后端、AI 扩展、浏览器端 Essentials 与测试生命周期支持。AI 相关部分包括：`Microsoft.Extensions.AI` 的源生成工具绑定、设备端聊天/嵌入 API（走 Apple Intelligence、Windows AI、Gem Nano 等系统能力）、面向 AI agent 的 MCP server 与 Copilot 技能安装。所有包均声明为实验性质，不适用 MAUI 官方支持政策，API 可能在版本间变动。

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

- `maui` CLI 提供环境诊断、SDK/模拟器管理与 DevFlow 自动化
- DevFlow 含视觉树检查、截图、网络监控与面向 AI agent 的 MCP server
- AI Attributes 通过 [ExportAIFunction] 源生成 AI 可调用工具
- Essentials.AI 提供设备端聊天完成、嵌入与工具调用 API

## 适用场景

- 为 MAUI 应用接入设备端聊天/嵌入能力
- 用 DevFlow 对 Android/iOS/macOS 应用做自动化检查与调试
- 在 Linux 或 WPF 桌面上以原生后端运行 MAUI 应用
- 搭建单项目结构的设备端测试流程

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Experimental packages and tooling for .NET MAUI. This repository hosts pre-release projects that are in active devel
> L17: |AI Extensions|Source-generated `Microsoft.Extensions.AI` tool bindings for MAUI and .NET apps.|
> L22: |Essentials.AI|On-device AI APIs for chat completion, embeddings, and tool calling in MAUI apps.|

## 星数曲线

```mermaid
xychart-beta
    title "dotnet/maui-labs 星数(近 12 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-30", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 238 --> 250
    line [239, 240, 242, 243, 244, 243, 244, 245, 246, 248, 249, 249]
```

2026-11-14 239 → 2026-12-13 249（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `e930b0531b38` · [字段定义](../../DATASET.md)*
