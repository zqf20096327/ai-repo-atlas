# h4lo-void/bageo-call

⭐ 87 · Rust · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/h4lo-void/bageo-call) · 个人维护 · 中文 README

**让 Gemini Live 用你自己的 SIM 接听和代打电话的自托管 AI 电话助手**

运行在备用已 root 安卓手机（Pixel）上的 AI 电话助手：用你自己的号码接听来电、可代为拨出电话，支持销售/诈骗电话拖延周旋、实时通话转录与摘要。通话经 Gemini Live 生成语音，需自备 Gemini API key 与网络。通过 KernelSU/Magisk 模块安装到手机，控制台可跑在电脑（Windows/macOS/Linux 安装包）或 Docker 镜像，也可完全独立运行在手机上。无法离线运行，不支持 iPhone。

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

- 用自有 SIM 卡的备用安卓手机以本人号码接听/代打电话
- 销售与诈骗电话"让对方继续说"策略，不泄露信息不承诺
- 实时通话转录、摘要与来电筛选
- 提供 KernelSU/Magisk 模块、桌面安装包与 Docker 镜像多种部署方式

## 适用场景

- 未接来电自动转给 AI 代接并生成摘要
- 拦截销售和诈骗电话让 AI 拖延周旋
- 把要做的事写给 AI 让它替我打电话

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L10: Bageo answers calls on your own number, and can place calls for you. Self-hosted and open source. You need a rooted
> L24: - **Answers calls.** It lets the phone ring once, then picks up in the answer style you chose. It hangs up when the
> L73: **Can it run offline, without Google?** No. Calls go through Gemini Live. You need a network and a key. See the Roa

## 星数曲线

```mermaid
xychart-beta
    title "h4lo-void/bageo-call 星数(近 13 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-20"]
    y-axis "stars" 31 --> 92
    line [44, 36, 51, 53, 64, 68, 70, 77, 78, 85, 86, 87, 87]
```

2026-11-21 44 → 2026-12-20 87（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `0446b459973f` · [字段定义](../../DATASET.md)*
