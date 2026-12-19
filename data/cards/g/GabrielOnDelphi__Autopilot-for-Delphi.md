# GabrielOnDelphi/Autopilot-for-Delphi

⭐ 64 · Pascal · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/GabrielOnDelphi/Autopilot-for-Delphi) · [官网](https://www.gabrielmoraru.com/autopilot) · 个人维护

**让 AI 助手自动测试 Delphi 应用的 GUI 桥接库**

面向 Delphi 开发者的 MCP 式桥接库：让 AI 助手（Claude Code、Cursor 等）能操作正在运行的 Delphi 程序，包括点击按钮、输入文本、读取标签、勾选复选框与截图，后台执行不占用鼠标。接入方式为在 DPR 文件中加入一行代码，仅安装在 Debug 构建，Release 构建不受影响；通信走本地管道，不开网络端口、不存密码令牌，仅限本机 AI agent 访问。同一套能力也可在无 AI 的 DUnitX 单元测试中复用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 可点击按钮、输入、读取控件并截图，后台执行不动鼠标
- 接入仅需在 DPR 文件加一行代码，无第三方依赖
- 仅 Debug 构建生效，本地管道通信拒绝网络客户端
- 同一能力可用于无 AI、无 token 消耗的 DUnitX GUI 测试

## 适用场景

- 让 AI 助手代替人工点击与验证 Delphi 程序界面
- 用自然语言驱动应用执行多步操作流程并检查结果
- 编写可重复执行的 GUI 自动化单元测试

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L1: Autopilot for Delphi closes the gap between the AI and your running Delphi app
> L11: Autopilot allows the AI to click the buttons, type into the edit boxes, read the labels, click the checkboxes, take
> L51: - Claude Code, Kai, Claude Desktop, Cursor, Cline.

## 星数曲线

```mermaid
xychart-beta
    title "GabrielOnDelphi/Autopilot-for-Delphi 星数(近 13 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 47 --> 65
    line [48, 49, 52, 53, 54, 55, 56, 57, 59, 61, 62, 64, 64]
```

2026-11-20 48 → 2026-12-19 64（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9df265deac7b` · [字段定义](../../DATASET.md)*
