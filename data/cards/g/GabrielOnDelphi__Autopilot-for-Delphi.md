# GabrielOnDelphi/Autopilot-for-Delphi

⭐ 68 · Pascal · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/GabrielOnDelphi/Autopilot-for-Delphi) · [官网](https://www.gabrielmoraru.com/autopilot) · 个人维护

**让 AI 助手操作运行中 Delphi 应用的 GUI 自动化 MCP 库**

面向 Delphi 开发者的 GUI 测试桥接库：通过 MCP 让 Claude 等 AI agent 在后台点击按钮、输入文本、读取标签、截图，无需改动窗体或业务代码；不移动用户鼠标，可边工作边测试。仅 Debug 构建生效，无开放网络端口、不落盘凭据。支持 Delphi 10.3–13，Win32/64（VCL/FMX）与 Android FMX，纯 PAS 代码无第三方依赖；同一套操作也可用于无 AI 的 DUnitX 可重复 GUI 测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI agent 可点击按钮、输入文本、读取标签与截图，不改业务代码
- 后台运行不移动鼠标，仅注入 Debug 构建
- 无开放端口与本地凭据存储，通信仅限本机 agent 与应用
- 同一 API 可驱动无 AI、零 token 的 DUnitX 可重复 GUI 测试

## 适用场景

- 让 AI 编译后自动点击界面验证功能
- 为 Delphi 应用编写可重复的 GUI 回归测试
- 用自然语言驱动应用完成操作流程

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L1: Autopilot for Delphi closes the gap between the AI and your running Delphi app
> L11: Autopilot allows the AI to click the buttons, type into the edit boxes, read the labels, click the checkboxes, take
> L57: - Claude Code, Kai, Claude Desktop, Cursor, Cline.

## 星数曲线

```mermaid
xychart-beta
    title "GabrielOnDelphi/Autopilot-for-Delphi 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 54 --> 69
    line [55, 56, 57, 59, 61, 62, 64, 65, 67, 68, 68]
```

2026-12-03 55 → 2027-01-01 68（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `bd74bbab27ac` · [字段定义](../../DATASET.md)*
