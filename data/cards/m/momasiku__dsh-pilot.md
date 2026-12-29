# momasiku/dsh-pilot

⭐ 246 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/momasiku/dsh-pilot) · [官网](https://www.npmjs.com/package/@momasiku/dsh-pilot) · 个人维护 · 中文 README

**DeepSeek Harness 的桌面操控插件：让模型看屏、动鼠标键盘**

面向 Windows 的 DeepSeek Harness 插件，提供 screen_view（截屏并以图像块交付）、desktop_control（鼠标/键盘/窗口操作）、desktop_sequence（批量动作单次往返）三个工具，使模型直接观察真实屏幕并驱动输入。通过常驻 PowerShell worker 降低动作与截图延迟，截图带坐标刻度尺与 per-monitor DPI 感知保证点击坐标，另支持读取 Windows UI Automation 控件树。安全机制包括风险分级前置确认、dryRun、遇错即停与 Esc 中断。要求 DSH 特定版本区间、Windows 与 PowerShell 5.1/7，需声明图像输入的模型线路。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- screen_view/desktop_control/desktop_sequence 三工具：截屏、输入注入、批量动作单次往返
- 截图带屏幕坐标刻度尺与 DPI 感知声明，附带交付尺寸比例换算
- 读取 Windows UI Automation 控件树，按控件矩形精确点击
- 风险分级、dryRun、遇错即停、Esc 取消令牌等安全机制

## 适用场景

- 让 DeepSeek Harness 代为操作 AutoCAD/WPS/浏览器等桌面软件
- 批量自动化 GUI 任务并减少模型与电脑的交互往返
- 通过控件树在不依赖截屏的情况下完成精确点击

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L20: > **给 DeepSeek Harness 装上眼睛和手——装在整个桌面上。**
> L24: DSH 原本只会"说"：它能推理、能写代码、能规划，但**看不见你的屏幕，也动不了你的鼠标**。于是看屏幕的是你、截图的是你、点按钮的是你、出错了汇报的也是你——你成了它的手、它的眼，还兼任它的报错信息。
> L159: 要求 DSH **0.1.5-rc.2 至 0.2.x**（即 `package.json` 里的 peer 范围，也是 `dsh plugin add` 在安装前的门禁）。环境要求：**Windows**、PowerShell

## 星数曲线

```mermaid
xychart-beta
    title "momasiku/dsh-pilot 星数(近 18 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 222 --> 248
    line [224, 225, 227, 229, 230, 232, 233, 235, 234, 236, 237, 238, 240, 243, 244, 245, 246, 246]
```

2026-11-30 224 → 2026-12-29 246（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `3f2ab07e2327` · [字段定义](../../DATASET.md)*
