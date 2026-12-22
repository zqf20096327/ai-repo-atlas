# h4lo-void/bageo-call

⭐ 87 · Rust · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/h4lo-void/bageo-call) · 中文 README

**用你自己的号码接听/拨打 AI 电话，需已 root 备用安卓机**

Bageo 是一个自托管的开源 AI 电话助手：运行在已 root 的备用 Android 手机（装 KernelSU/Magisk 模块）上，用机主自己的 SIM 卡通过 Gemini Live 接听和拨打电话。功能包括来电接听、销售/诈骗电话拖延对话、通话转录与摘要、按对方语言应答（限语音模型官方支持的语言）、代打电话。需要用户提供自己的 Gemini API key，无网络即不可用；不含紧急呼出。桌面端提供 Windows/macOS/Linux 安装包，也可全手机独立运行。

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

- 通过备用 root Android 手机用机主 SIM 接听/拨打 AI 电话
- 销售与诈骗来电的"拖延对话"策略，不泄露信息、不代为承诺
- 通话实时转录与摘要
- 提供 KernelSU/Magisk 模块安装与全手机独立运行模式

## 适用场景

- 漏接来电由 AI 代接并给出摘要
- 把销售和诈骗电话交给 AI 拖延对话
- 让 AI 按交代事项代打电话

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L10: Bageo answers calls on your own number, and can place calls for you. Self-hosted and open source. You need a rooted
> L24: - **Answers calls.** It lets the phone ring once, then picks up in the answer style you chose. It hangs up when the
> L26: - **Places calls for you.** Write down what needs doing, and it makes the call. If it is not sure, it asks you on s

## 星数曲线

```mermaid
xychart-beta
    title "h4lo-void/bageo-call 星数(近 12 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-22"]
    y-axis "stars" 31 --> 92
    line [36, 51, 53, 64, 68, 70, 77, 78, 85, 86, 87, 87]
```

2026-11-23 36 → 2026-12-22 87（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `93039a4fe6b3` · [字段定义](../../DATASET.md)*
