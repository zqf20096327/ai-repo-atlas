# momasiku/dsh-pilot

⭐ 238 · JavaScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/momasiku/dsh-pilot) · [官网](https://www.npmjs.com/package/@momasiku/dsh-pilot) · 个人维护 · 中文 README

**给 DeepSeek Harness 加屏幕视觉与鼠标键盘操控的 Windows 插件**

一个 DSH（DeepSeek Harness）插件，为宿主模型注册三个工具：screen_view 抓屏并作为图像块交付，desktop_control 执行鼠标、键盘、窗口聚焦等动作，desktop_sequence 在一次调用里批量执行动作序列。机制上通过 per-monitor DPI 感知与坐标刻度尺保证点击坐标可信，用常驻 PowerShell worker 降低往返延迟，支持 UI Automation 控件树读取、风险级别声明、dryRun 与 Esc 中断。要求 Windows、PowerShell 5.1/7 与支持图像输入的模型线路。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- screen_view 以真实图像块交付屏幕截图，附坐标刻度尺与光标/前台窗口信息
- desktop_sequence 一次调用批量执行动作，配合 frameHash 跳过未变化帧
- 读取 Windows UI Automation 控件树，按精确矩形点击
- 风险分级声明、dryRun 校验、遇错即停与 Esc 取消令牌

## 适用场景

- 让 DSH 模型直接在 AutoCAD 命令行里逐步绘图
- 自动操作 WPS/LibreOffice 表格并保存
- 用模型驱动浏览器或桌面应用完成多步操作流程

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L20: > **给 DeepSeek Harness 装上眼睛和手——装在整个桌面上。**
> L26: **dsh-pilot 把这个环闭上**：模型直接看真实像素，然后自己动手。
> L159: 要求 DSH **0.1.5-rc.2 至 0.2.x**（即 `package.json` 里的 peer 范围，也是 `dsh plugin add` 在安装前的门禁）。环境要求：**Windows**、PowerShell

## 星数曲线

```mermaid
xychart-beta
    title "momasiku/dsh-pilot 星数(近 22 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 207 --> 240
    line [209, 211, 212, 213, 214, 217, 219, 221, 223, 224, 225, 227, 229, 230, 232, 233, 235, 234, 236, 237, 238, 238]
```

2026-11-19 209 → 2026-12-18 238（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `e25d1258a42d` · [字段定义](../../DATASET.md)*
