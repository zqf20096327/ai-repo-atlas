# h4lo-void/bageo-call

⭐ 77 · Rust · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/h4lo-void/bageo-call) · 个人维护 · 中文 README

**用备用安卓机以真实号码接听/代打电话的 AI 电话助手**

自托管开源的 AI 电话助理：一张备用 SIM 装入已 root 的安卓机，电脑端程序通过 USB/Wi-Fi 传输通话音频并连接 Gemini Live，在响铃期间接入，实测中位首字延迟约 0.43 秒。功能包括接听来电、对推销/诈骗电话拖慢周旋最长 30 分钟、按一句指令代打电话（超出授权需向用户确认）、通话录音/转写/摘要、79 种语言与 74 个地区口音、32 通道通知。另有免电脑的纯手机版（Magisk/KernelSU 模块）。需 root 安卓 10+、常开电脑与 Gemini API key。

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

- 以自有 SIM 号码接听与外呼，来电响铃期间接入
- Stall Mode 将推销/诈骗电话拖慢周旋至 30 分钟
- 通话转写、摘要与 32 通道通知（Telegram/Discord/Slack/LINE 等）
- 纯手机版模块可脱离电脑独立运行，配 Google AI Studio 免费 key

## 适用场景

- 用真实手机号自动接听快递/外卖等来电并汇总内容
- 让 AI 拖住诈骗与推销电话并留录音转写
- 一句话让 AI 代为订位、问库存、改约
- 接听国外来电时按对方语言自动切换应答

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L5:  AI phone assistant for your real phone number: Gemini Live answers and makes your calls.
> L116:  How Bageo works: the caller reaches your spare rooted phone over the mobile network; the phone passes the call au

## 星数曲线

```mermaid
xychart-beta
    title "h4lo-void/bageo-call 星数(近 11 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 26 --> 81
    line [30, 35, 44, 36, 51, 53, 64, 68, 70, 77, 77]
```

2026-11-15 30 → 2026-12-05 77（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `c09c25a42ab6` · [字段定义](../../DATASET.md)*
