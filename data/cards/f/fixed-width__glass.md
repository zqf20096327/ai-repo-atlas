# fixed-width/glass

⭐ 33 · Rust · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/fixed-width/glass) · [官网](https://fixedwidth.tech/glass) · 组织维护

**给编码 agent 驱动原生 GUI 应用的 MCP 服务器**

一个 Rust 编写的 MCP 服务器，为 AI 编码 agent 提供 build→see→interact→debug 闭环：启动 GUI 应用、读取无障碍树或截图、注入鼠标键盘输入、读取日志并检测视觉变化，使 agent 能独立构建和调试 UI 应用。以外部黑盒方式驱动任意工具包编写的原生应用，提供 X11/Wayland/Windows/Android/iOS/macOS 后端，通过 stdio 或 Streamable HTTP 传输 MCP 协议，默认 18 工具精简配置可扩展为完整配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从无障碍树读取命名控件，无需截图即可验证 UI 变化
- 6 个平台后端（X11/Wayland/Windows/Android/iOS/macOS）
- glass_diff 通过 changed_pct 与 bbox 验证变化而不生成新图像
- 可选会话录制（--trace-dir）与 trace 检查/导出为 ZIP

## 适用场景

- 让编码 agent 自己复现并修复 GUI 应用的界面 bug
- agent 构建完 UI 后自动点击验证功能是否生效
- 无障碍树缺失的 canvas 应用用截图加点击方式驱动

## 场景标签

`编码 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: A Rust MCP server that gives an AI coding agent a closed **build →
> L12: Glass lets an agent launch a GUI app, capture what is on screen, inject mouse and keyboard input, read
> L16: Glass drives apps as an external black box, so it works with any native GUI app regardless of toolkit

## 星数曲线

```mermaid
xychart-beta
    title "fixed-width/glass 星数(近 7 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-11-25", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-08"]
    y-axis "stars" 19 --> 34
    line [20, 21, 27, 28, 32, 33, 33]
```

2026-11-08 20 → 2026-12-08 33（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `75a7abdd635a` · [字段定义](../../DATASET.md)*
