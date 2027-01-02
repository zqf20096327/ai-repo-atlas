# zoicware/RemoveWindowsAI

⭐ 13,723 · PowerShell · MIT · 推送 2026-12-31 · [GitHub](https://github.com/zoicware/RemoveWindowsAI) · 个人维护

**强制移除 Windows 11 中 Copilot、Recall 等 AI 功能的脚本**

面向 Windows 11 的 PowerShell 脚本，移除/禁用系统内 AI 组件：Copilot、Recall、AI Experiments、AI Fabric 服务、Voice Access、Defender AI、NPU 等，并通过自定义 Windows Update 包阻止 AI 包在 CBS 存储中重装、删除隐藏/锁定的 AI appx 包与计划任务。提供 UI、非交互模式与按选项运行，支持备份模式创建还原点并可 revert。要求 Windows PowerShell 5.1（不支持 PowerShell 7），需管理员权限；部分杀软可能误报。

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

- 移除/禁用 Copilot、Recall、Voice Access、Defender AI 等多类 AI 组件
- 安装自定义更新包防止 AI 包在 CBS 存储中重装
- 提供备份模式（还原点）与 revert 模式可完整回退
- 支持 UI、非交互与按选项/排除选项运行

## 适用场景

- 移除 Windows 11 中不想要的 AI 功能以减少数据收集
- 清理系统内残留的隐藏 AI 包与计划任务
- 用经典版应用替换含 AI 功能的现代应用

## 场景标签

 · 领域:系统工具/隐私

## 证据(README 行号)

> L3: In Windows 11 22H2 Microsoft began adding AI features like Copilot and Recall. Since then, additional AI driven comp
> L9:  - Disable Copilot
> L67:  > Running the script with PowerShell 7 is no longer supported and it WILL cause issues, to avoid this ensure you a

## 星数曲线

```mermaid
xychart-beta
    title "zoicware/RemoveWindowsAI 星数(近 26 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 13452 --> 13747
    line [13530, 13538, 13544, 13553, 13476, 13594, 13599, 13604, 13605, 13617, 13620, 13624, 13635, 13637, 13640, 13642, 13644, 13649, 13655, 13665, 13671, 13675, 13697, 13718, 13723, 13723]
```

2026-10-30 13,530 → 2027-01-02 13,723（+193）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `8ea60f7de3f1` · [字段定义](../../DATASET.md)*
