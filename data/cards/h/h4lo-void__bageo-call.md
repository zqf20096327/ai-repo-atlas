# h4lo-void/bageo-call

⭐ 71 · Rust · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/h4lo-void/bageo-call) · 个人维护 · 中文 README

**用自己的手机号接听/代打电话的 AI 电话助手**

在一部带 SIM 卡的已 root 安卓手机（如 Pixel）上运行的开源自托管电话助手：通过 KernelSU/Magisk 模块以特权系统权限向通话注入声音，由 Gemini Live 接听来电、按所选风格应答、对推销和诈骗电话拖延周旋、代用户外呼并在不确定时在屏幕上询问，提供实时转写、通话摘要与来电者语言跟随。需自备 Gemini API key，不能离线运行；管理端提供 Windows/macOS/Linux 桌面程序、Docker 镜像或手机独立部署三种形态。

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

- 通过 root 模块在自己号码上接听与外呼，来电转写与摘要
- 推销/诈骗电话『继续聊下去』拖延模式，不透露信息、不承诺
- 支持主号呼叫转移、仅未接来电转给 AI
- 管理端支持桌面安装包、Docker 镜像与手机 standalone 模块三种部署

## 适用场景

- 用备用 Android 手机替我接听漏接来电
- 让 AI 拖住推销和诈骗电话并给我摘要
- 替我打电话办事并实时查看转写

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L10: Bageo answers calls on your own number, and can place calls for you. Self-hosted and open source. You need a rooted
> L24: - **Answers calls.** It lets the phone ring once, then picks up in the answer style you chose. It hangs up when the
> L74: **Can it run offline, without Google?** No. Calls go through Gemini Live. You need a network and a key. See the Roa

## 星数曲线

```mermaid
xychart-beta
    title "h4lo-void/bageo-call 星数(近 13 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 48 --> 91
    line [51, 53, 64, 68, 70, 77, 78, 85, 86, 87, 88, 71, 71]
```

2026-11-27 51 → 2026-12-26 71（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `e34d98526554` · [字段定义](../../DATASET.md)*
