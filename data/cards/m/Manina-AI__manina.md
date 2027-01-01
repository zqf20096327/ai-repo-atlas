# Manina-AI/manina

⭐ 330 · TypeScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Manina-AI/manina) · [官网](https://manina.ai/cli) · 组织维护 · 中文 README

**让 Claude Code/Codex 等 agent 控制真实 iPhone/Android 手机**

Manina 是一个 CLI 工具，在 Windows/macOS/Linux 上驱动真实手机：iPhone 通过 AirPlay 镜像与蓝牙一次性配对，Android 通过视频流与 UHID 触控。任务由托管的自研 phone-use 模型 Manina-4B-Lite 执行并计入账户余额；另提供 Locate API（截图+语句返回点击坐标）与开放权重模型 Manina-4B-HD。通过 manina skill install 或 MCP 服务器接入编码 agent。使用与付费绑定 Manina 账户。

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

- 发送一句目标，由 Manina-4B-Lite 定位并执行手机步骤
- iPhone 经 AirPlay+蓝牙配对，README 称无需 Mac/越狱/开发者模式
- 开放权重 grounding 模型 Manina-4B-HD-1.0 与 Locate API
- manina skill install / manina mcp 接入 Claude Code 与 Codex

## 适用场景

- 让编码 agent 在真机上代我操作 iPhone 或 Android
- 用一句命令在手机上执行任务（如打开设置进 Wi-Fi）
- 调用 Locate API 获取截图上元素的点击坐标

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Let Claude Code, Codex or any AI agent control a real iPhone or Android phone.**
> L7: No Mac required, no jailbreak, no board: Manina CLI runs on Windows or macOS and drives one real phone or many with 
> L46: Manina looks at a live video of the phone's screen, not at screenshots, and acts with a model trained for phones.

## 星数曲线

```mermaid
xychart-beta
    title "Manina-AI/manina 星数(近 21 点)"
    x-axis ["2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 0 --> 362
    line [3, 37, 62, 66, 69, 79, 81, 269, 281, 286, 287, 292, 296, 301, 306, 309, 310, 313, 321, 327, 330]
```

2026-12-09 3 → 2027-01-01 330（+327）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a0fd86cd3bc2` · [字段定义](../../DATASET.md)*
