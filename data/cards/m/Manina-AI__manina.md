# Manina-AI/manina

⭐ 81 · TypeScript · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/Manina-AI/manina) · [官网](https://manina.ai/cli) · 组织维护

**终端操控真实手机执行任务的 agent CLI**

Manina 是一个命令行工具：用户在终端输入自然语言任务（如打开设置、做计算器运算），其自研模型生成计划并逐步执行点击与输入，直接操作通过 AirPlay/蓝牙连接的 iPhone 或经 adb 连接的 Android 手机，运行按 Manina 账户计费。提供 iPhone 配对、Android 无线调试配对、iOS Simulator 支持、设备诊断等命令。面向需要在终端或编码 agent（Claude Code、Codex）中自动化真机操作的开发者。0.2.0 之后版本采用 Business Source License 1.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言任务由自有模型转为真机上的点击与输入操作
- iPhone 经 AirPlay/蓝牙配对，Android 经 adb（USB 或 Wi-Fi）连接，无需额外硬件
- manina skill install 将命令集成到 Claude Code 与 Codex，也可作为 Claude Code 插件安装
- manina devices 列出可达设备，manina doctor 给出排查步骤

## 适用场景

- 在终端用一句话让 AI 操作真实手机完成任务
- 让 Claude Code / Codex 会话中调用手机操作命令
- 用 iOS Simulator 作为目标设备进行自动化操作

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Use a real phone from your terminal.**
> L77: Tasks run on Manina's own model, billed to your Manina account (prices). `manina auth` shows what is connected.
> L97: manina skill install      # for Claude Code and Codex; `manina skill install claude` for one

## 星数曲线

```mermaid
xychart-beta
    title "Manina-AI/manina 星数(近 7 点)"
    x-axis ["2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 0 --> 88
    line [3, 37, 62, 66, 69, 79, 81]
```

2026-12-09 3 → 2026-12-17 81（+78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `96af0c612550` · [字段定义](../../DATASET.md)*
