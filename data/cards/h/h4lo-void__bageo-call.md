# h4lo-void/bageo-call

⭐ 87 · Rust · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/h4lo-void/bageo-call) · 个人维护 · 中文 README

**用 AI 接听和代打自己手机号的来电助手**

通过一台插有自己 SIM 卡的已 root 备用 Android 手机（Pixel）实现：Gemini Live 接听来电并代用户拨打电话，提供来电筛选、销售/诈骗电话拖延对话、通话转录与摘要。支持按来电者语言应答，AI 不自行同意付款或协议。自托管、开源，桌面端提供 Windows/macOS/Linux 包，手机端以 KernelSU/Magisk 模块安装，需自备 Gemini API key。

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

- 来电由 Gemini Live 以用户选择的应答风格接听，检测到告别语后挂断
- 'Keep them talking' 模式拖延销售/诈骗电话，不泄露信息、不承诺
- 可代用户拨打电话，不确定时在屏幕上询问用户
- 提供通话实时转录、摘要与本地控制台（localhost:8787）

## 适用场景

- 用 AI 接听未接来电并生成通话摘要
- 筛选和拖延销售、诈骗来电
- 让 AI 代打电话处理事务并查看结果

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L10: Bageo answers calls on your own number, and can place calls for you. Self-hosted and open source. You need a rooted
> L24: - **Answers calls.** It lets the phone ring once, then picks up in the answer style you chose. It hangs up when the
> L73: **Can it run offline, without Google?** No. Calls go through Gemini Live. You need a network and a key. See the Roa

## 星数曲线

```mermaid
xychart-beta
    title "h4lo-void/bageo-call 星数(近 14 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-19"]
    y-axis "stars" 30 --> 92
    line [35, 44, 36, 51, 53, 64, 68, 70, 77, 78, 85, 86, 87, 87]
```

2026-11-20 35 → 2026-12-19 87（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `6382afc7e7aa` · [字段定义](../../DATASET.md)*
