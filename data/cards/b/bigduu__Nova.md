# bigduu/Nova

⭐ 29 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/bigduu/Nova) · [官网](https://bigduu.github.io/Pavilion/) · 个人维护 · 中文 README

**跨平台 computer-use MCP 服务器，让 AI 代理控制桌面**

用 Rust 编写的 MCP 服务器，通过 MCP 协议向代理暴露桌面控制能力：截图、OCR（Apple Vision / Windows OCR）、指针与键盘输入、剪贴板、窗口管理和无障碍（AX/UIA）操作，覆盖 macOS、Windows 与 Linux（X11/Wayland）。附带 nova live 浮动助手、nova agent 工具代理和模型中心，支持 OpenAI 兼容 API、本地 Ollama/LM Studio 预设与本地模型下载校验。交互动作采用预览-确认机制，本地模型不提供 agent 工具规划。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 提供截图、OCR、输入、剪贴板、窗口与 AX/UIA 无障碍操作
- AX-first 读取/激活带陈旧快照拒绝与 64 步批量操作上限
- 模型中心支持 OpenAI 兼容 API、本地 Ollama/LM Studio 预设与本地模型 SHA-256 校验下载
- 执行前预览并逐项确认，支持语音输入与设备端语音识别

## 适用场景

- 让 Claude 等 MCP 客户端代理操作 macOS/Windows 桌面应用
- 通过浮动助手用自然语言执行打开应用、点击按钮等桌面任务
- 接入本地模型在离线环境下完成窗口控件定位与匹配

## 场景标签

`GUI 自动化` `OCR` `语音识别` `推理引擎` · 领域:效率与自动化

## 证据(README 行号)

> L7: **Control macOS, Windows and Linux desktops through MCP.** Nova provides
> L20: - **Accessibility-first control (v0.3.0):** AX-first `ax_read` / `ax_activate`
> L36: After installing Nova 0.3.8, run `nova live` to open the floating

## 星数曲线

```mermaid
xychart-beta
    title "bigduu/Nova 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-12-07", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-23"]
    y-axis "stars" 24 --> 30
    line [25, 26, 28, 27, 29, 29]
```

2026-11-24 25 → 2026-12-23 29（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 low · 依据 README sha `236fd4a734a9` · [字段定义](../../DATASET.md)*
