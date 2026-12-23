# h4lo-void/bageo-call

⭐ 88 · Rust · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/h4lo-void/bageo-call) · 个人维护 · 中文 README

**用自己的号码在备用 Android 上由 AI 接听和拨打电话**

Bageo 是自托管的开源 AI 电话助手：在带自己 SIM 卡的已 root 备用 Android（Pixel）上，通过 KernelSU/Magisk 模块将 Gemini Live 接入真实通话，实现接听来电、筛选推销与诈骗电话（可让对方持续空谈）、代打电话、生成通话转录与摘要，并按来电者语言应答。桌面端管理台有 Windows/macOS/Linux 安装包，手机端也可独立运行全部功能；必须联网使用 Gemini key，不支持 iPhone。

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

- 接听真实号码来电，识别对方道别后自动挂断
- 推销/诈骗电话筛选模式：只提问、不透露信息、不答应任何事
- 提供通话实时转录与摘要
- 通过 KernelSU/Magisk 模块安装，支持桌面端或手机独立两种部署

## 适用场景

- 漏接的电话转交给 AI 代接并拿到摘要
- 拦截推销和诈骗电话并拖延对方
- 让 AI 按写好的事项代打电话

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L10: Bageo answers calls on your own number, and can place calls for you. Self-hosted and open source. You need a rooted
> L24: - **Answers calls.** It lets the phone ring once, then picks up in the answer style you chose. It hangs up when the
> L74: **Can it run offline, without Google?** No. Calls go through Gemini Live. You need a network and a key. See the Roa

## 星数曲线

```mermaid
xychart-beta
    title "h4lo-void/bageo-call 星数(近 12 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-23"]
    y-axis "stars" 31 --> 93
    line [36, 51, 53, 64, 68, 70, 77, 78, 85, 86, 87, 88]
```

2026-11-24 36 → 2026-12-23 88（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `67418c3631f9` · [字段定义](../../DATASET.md)*
