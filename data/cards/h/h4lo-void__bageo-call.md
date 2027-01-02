# h4lo-void/bageo-call

⭐ 72 · Rust · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/h4lo-void/bageo-call) · 个人维护 · 中文 README

**用你自己的手机号接听/代打电话的自托管 AI 电话助手**

Bageo 通过一台已 root 的备用 Android 手机（带自己的 SIM）接听来电并代打电话，底层走 Gemini Live 语音模型，需自备 Gemini API key 与网络。功能包括按所选风格应答、筛选推销与诈骗电话（"让他们继续说"策略）、按指令代打电话且不承诺付款或额外费用、按来电者语言应答、实时转录与摘要。提供桌面控制台（Windows/macOS/Linux 安装包或 Docker 镜像）与手机端 KernelSU/Magisk 模块两种部署方式，也支持全部运行在手机上的 standalone 模块。无法离线运行。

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

- 接听来电、实时转录并生成摘要，对方道别后自动挂断
- 筛选推销/诈骗电话，AI 不透露信息、不达成任何承诺
- 按书面指令代打电话，仅同意指令内容，不承诺定金或额外费用
- 使用 SIM 所属真实号码，支持运营商呼叫前转移错过来电

## 适用场景

- 让 AI 代接外卖/快递等日常来电并记录留言
- 拖延推销与诈骗电话避免泄露个人信息
- 委托 AI 打电话预约（如订位，含备选时间）

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L10: Bageo answers calls on your own number, and can place calls for you. Self-hosted and open source. You need a rooted
> L24: - **Answers calls.** It lets the phone ring once, then picks up in the answer style you chose. It hangs up when the

## 星数曲线

```mermaid
xychart-beta
    title "h4lo-void/bageo-call 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-23", "2026-12-25", "2026-12-30", "2027-01-02"]
    y-axis "stars" 70 --> 89
    line [77, 78, 85, 86, 87, 88, 71, 72, 72]
```

2026-12-04 77 → 2027-01-02 72（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `7572e803e4e4` · [字段定义](../../DATASET.md)*
