# clivejefferies/mobile-debug-tools

⭐ 16 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/clivejefferies/mobile-debug-tools) · 个人维护

**让 coding agent 通过 MCP 控制与检查 Android/iOS 应用的工具**

提供一套 MCP 服务器与 agent 插件，使 agent 客户端能构建、安装、控制并检查运行中的 Android、iOS 和 KMP 应用：通过 ADB 或 Xcode/idb 执行 UI 操作与断言、截图、读取日志、收集 Perfetto/Instruments 性能追踪，并支持附加运行时调试器。共 57 个工具，可用 toolset profile 精简以减少 schema token。支持以插件形式安装到多个 agent 客户端，或以 stdio MCP 服务器直接配置。要求 Node.js >= 22 及对应平台工具链；Flutter 与 React Native 未测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 面向 agent 的 57 个 MCP 工具：UI 操作、截图、日志、状态断言
- 证据关联机制将观测与触发动作链接
- 支持 Perfetto/Instruments 性能追踪与断点调试
- 插件一键安装或 stdio MCP 直接配置两种接入方式

## 适用场景

- 让 agent 构建安装应用后自动导航到新界面并验证控件行为
- 复现操作序列以检查 bug 修复或回归
- 排查应用失败时收集日志、截图与调试快照
- 在慢流程中捕获性能追踪并附加运行时调试器

## 场景标签

`编码 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L4: Build, install, control, and inspect Android and iOS apps from an MCP-compatible
> L46: Your agent client launches a local MCP server and communicates with it over
> L23: Mobile Debug Tools gives a coding agent access to a running app, so development

## 星数曲线

```mermaid
xychart-beta
    title "clivejefferies/mobile-debug-tools 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-15", "2026-12-21", "2027-01-02"]
    y-axis "stars" 13 --> 17
    line [14, 15, 16, 16]
```

2026-12-04 14 → 2027-01-02 16（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d5f0bcab6a85` · [字段定义](../../DATASET.md)*
