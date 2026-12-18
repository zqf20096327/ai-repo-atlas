# h4lo-void/bageo-call

⭐ 87 · Rust · AGPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/h4lo-void/bageo-call) · 个人维护 · 中文 README

**用你自己的号码接听和拨打 AI 电话的自托管助手**

Bageo 运行在一台装有自己 SIM 卡的已 root Android 手机（Pixel）上，通过 Gemini Live 接听来电并为用户拨出电话。功能包括：接听后按所选风格应答、对方道别即挂断；对推销与诈骗电话开启"拖住对方"模式追问且不透露信息；代打电话时仅执行清单内容，不确定时屏幕询问用户。提供通话转录与摘要，支持来电者语言应答。控制台为桌面程序（Windows/macOS/Linux），也可仅以手机模块独立运行；需自备 Gemini API key，无法离线使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 接听来电并按所选风格应答，对方道别自动挂断
- 对推销/诈骗电话拖住对方追问且不透露信息、不代作承诺
- 代打电话并输出通话转录与摘要
- 手机模块通过 KernelSU 或 Magisk 安装，或 Docker 镜像部署

## 适用场景

- 漏接来电由 AI 代接并给出摘要
- 拦截推销和诈骗电话并拖延对方
- 让 AI 按待办清单代打电话

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L10: Bageo answers calls on your own number, and can place calls for you. Self-hosted and open source. You need a rooted
> L14: - **Answers calls.** It lets the phone ring once, then picks up in the answer style you chose. It hangs up when the

## 星数曲线

```mermaid
xychart-beta
    title "h4lo-void/bageo-call 星数(近 14 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-18"]
    y-axis "stars" 30 --> 92
    line [35, 44, 36, 51, 53, 64, 68, 70, 77, 78, 85, 86, 87, 87]
```

2026-11-19 35 → 2026-12-18 87（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `83b854ab6e6c` · [字段定义](../../DATASET.md)*
