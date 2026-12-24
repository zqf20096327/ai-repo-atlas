# GabrielOnDelphi/Autopilot-for-Delphi

⭐ 65 · Pascal · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/GabrielOnDelphi/Autopilot-for-Delphi) · [官网](https://www.gabrielmoraru.com/autopilot) · 个人维护

**让 AI 操控运行中 Delphi 应用界面的 MCP 测试库**

面向 Delphi 开发者的 GUI 自动化库，通过 MCP 让 AI 助手点击按钮、输入文本、读取标签、勾选复选框并截屏，全程后台进行、不移动用户鼠标，且无需修改窗体或业务代码。仅 Debug 构建生效，无开放网络端口、不存储凭据，管道通信拒绝网络来源。支持 Delphi 10.3–13 的 VCL/FMX 与 Android (FMX)。无 AI 时也可用于 DUnitX 可重复 GUI 测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 可点击按钮、输入、读取标签并截屏，后台执行不占用鼠标
- 接入只需在 DPR 文件加一行代码
- 无 AI 也能运行 DUnitX 可重复 GUI 测试，无需 tokens
- 仅 Debug 构建生效，无开放端口、无网络可达性

## 适用场景

- 让 AI 在无人操作下测试 Delphi 应用的界面流程
- 用自然语言驱动应用完成操作验证（如点击、保存）
- 编写无 AI 参与的可重复 GUI 单元测试

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L1: Autopilot for Delphi closes the gap between the AI and your running Delphi app
> L11: Autopilot allows the AI to click the buttons, type into the edit boxes, read the labels, click the checkboxes, take
> L33: Your DUnitX tests start the app, click, type, read the labels and check the result with `Assert`.

## 星数曲线

```mermaid
xychart-beta
    title "GabrielOnDelphi/Autopilot-for-Delphi 星数(近 13 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-24"]
    y-axis "stars" 48 --> 66
    line [49, 52, 53, 54, 55, 56, 57, 59, 61, 62, 64, 65, 65]
```

2026-11-25 49 → 2026-12-24 65（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `11689a40e232` · [字段定义](../../DATASET.md)*
