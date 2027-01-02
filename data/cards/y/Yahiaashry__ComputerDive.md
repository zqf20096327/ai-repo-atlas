# Yahiaashry/ComputerDive

⭐ 7 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Yahiaashry/ComputerDive) · 个人维护

**让 AI agent 通过 MCP 控制桌面 OS 的 Rust 引擎**

用 Rust 编写的跨平台 Computer Use 引擎，通过单个二进制与 JSON-RPC 2.0 MCP 服务器向 AI agent 提供 9 个桌面控制工具：截图、鼠标、键盘、窗口管理、剪贴板、原子动作批处理等。三个平台分别调用原生系统 API（Win32/CoreGraphics/X11），核心模块声明 forbid(unsafe_code)，内置 ESC 中止、(0,0) 角落保护、危险热键拦截、速率限制与 JSONL 审计日志。以 Antigravity 插件形式全局安装后在对话中以 /computerdive 调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器提供 9 个桌面控制工具（截图/鼠标/键盘/窗口/剪贴板/批处理）
- ESC kill-switch、(0,0) failsafe、危险热键拦截与 JSONL 审计日志等安全机制
- 帧去重、紧凑 JSON、活动窗口裁剪、原子动作批处理以减少多模态 token 消耗
- Windows/macOS/Linux 三平台原生 API 实现，跨平台 HUD 覆盖层

## 适用场景

- 让 Antigravity 中的 agent 代为操作桌面应用完成搜索、编辑等任务
- 通过 MCP 将桌面控制能力接入自己的 agent 工作流
- 需要精确 DPI/Retina 坐标映射的多显示器自动化

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9:  A cross-platform, Antigravity-native Computer Use engine written in Rust for Windows , macOS , and Linux — featurin
> L13: **ComputerDive** gives AI agents direct, reliable visual control over desktop operating systems through a single li
> L46: |`src/mcp.rs`|`#![forbid(unsafe_code)]`|Zero-overhead JSON-RPC 2.0 stdio MCP server exposing 9 lean tools with comp

## 星数曲线

```mermaid
xychart-beta
    title "Yahiaashry/ComputerDive 星数(近 6 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 8
    line [3, 4, 5, 6, 7, 7]
```

2026-12-27 3 → 2027-01-02 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `0498574552f8` · [字段定义](../../DATASET.md)*
