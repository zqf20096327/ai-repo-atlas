# zoicware/RemoveWindowsAI

⭐ 13,655 · PowerShell · MIT · 推送 2026-12-23 · [GitHub](https://github.com/zoicware/RemoveWindowsAI) · 个人维护

**强制移除 Windows 11 中 Copilot、Recall 等 AI 功能的 PowerShell 脚本**

面向 Windows 11 的 PowerShell 脚本（Windows PowerShell 5.1 运行，不支持 PowerShell 7），用于移除系统内置 AI 功能：禁用 Copilot、Recall、Office 与 Edge 中的 Copilot、Paint/Notepad/照片等应用的 AI 功能、AI Appx 包与 CBS 存储中的隐藏 AI 包，并通过自定义更新包防止 AI 包重装。提供 UI、命令行选项（含排除模式）、备份模式创建还原点及还原命令。提醒杀软可能误报，建议先在虚拟机测试；Insider 版新增的 AI 功能需等稳定版发布后才被支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 0,6 位贡献者
- 涨星:近 1 天 **+11**(自 20261016 起算)
- 平台:WINDOWS · 协议:—

## 能力要点

- 移除 Copilot、Recall、AI Appx 包与 CBS 隐藏 AI 包，并通过更新包防止重装
- 提供 UI 与命令行模式，支持指定/排除选项、备份模式与还原
- 更新后定时检查并移除新装的 AI 功能
- 可安装经典版 Notepad/Paint/截图工具/照片查看器替换现代版

## 适用场景

- 移除 Windows 11 系统内置的 Copilot 与 Recall 功能
- 更新后自动清理新安装的 AI 组件
- 用经典版应用替换内置的现代 AI 应用

## 场景标签

 · 领域:系统工具/隐私清理

## 证据(README 行号)

> L3: In Windows 11 22H2 Microsoft began adding AI features like Copilot and Recall. Since then, additional AI driven comp
> L43:  - **Disable NPU Device**
> L67:  > Running the script with PowerShell 7 is no longer supported and it WILL cause issues, to avoid this ensure you a

## 星数曲线

```mermaid
xychart-beta
    title "zoicware/RemoveWindowsAI 星数(近 28 点)"
    x-axis ["2026-10-21", "2026-10-22", "2026-10-23", "2026-10-24", "2026-10-25", "2026-10-26", "2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 13377 --> 13680
    line [13402, 13410, 13427, 13460, 13476, 13487, 13496, 13511, 13521, 13530, 13538, 13544, 13553, 13476, 13594, 13599, 13604, 13605, 13617, 13620, 13624, 13635, 13637, 13640, 13642, 13644, 13649, 13655]
```

2026-10-21 13,402 → 2026-12-24 13,655（+253）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `f117fa0e1b63` · [字段定义](../../DATASET.md)*
