# LSUDOKO/Phone-Senses

⭐ 69 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/LSUDOKO/Phone-Senses) · [官网](https://phone-senses.pages.dev) · 个人维护

**让 Hermes Agent 读取安卓手机通知/SMS/UPI 的插件**

为 Hermes Agent 提供安卓手机感知能力的插件，经 Termux:API 读取通知、SMS、通话记录、联系人、位置、电池，并解析银行/UPI 短信生成消费统计、账单与订阅清单；内置规则式诈骗 tripwire，综合来电、屏幕共享应用、OTP 与扣款给出风险等级并语音告警。发短信、打电话、拍照等动作须经批准面板确认，OTP 默认隐藏，短信文本不落盘。架构为手机端 stdlib-only Python helper 与笔记本端插件经 HMAC 签名 HTTP 通信，要求 Hermes Agent 0.23+、F-Droid 版 Termux 及同 Wi-Fi 或 Tailscale。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 26 个工具覆盖通知、SMS、通话、位置、剪贴板、拍照等 Termux:API 能力
- 规则式诈骗 tripwire 综合通话/屏幕共享/OTP/扣款输出风险等级与建议
- 发送类动作经批准面板确认，OTP 掩码、短信文本不存储
- helper 仅用 Python 标准库，--mock 模式可在笔记本上试运行

## 适用场景

- 用自然语言查询本周银行和 UPI 消费、待缴账单与订阅
- 来电时实时判断是否为诈骗并在手机上语音告警
- 通过 Hermes 批准流程从本机 SIM 发短信、打电话
- 远程响铃、定位、朗读与剪贴板同步找回手机

## 场景标签

 · 领域:移动设备/AI Agent 工具

## 证据(README 行号)

> L1: Phone Senses — give Hermes your Android phone
> L157: Laptop: Hermes + Phone Senses plugin  ──HMAC-signed HTTP (Wi-Fi or Tailscale)──►  Android phone: Termux
> L182: - Hermes Agent `0.23.0` or newer, on macOS, Linux or Windows/WSL.

## 星数曲线

```mermaid
xychart-beta
    title "LSUDOKO/Phone-Senses 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 13 --> 74
    line [18, 46, 59, 68, 69, 69]
```

2026-11-30 18 → 2026-12-06 69（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `5864fe999d33` · [字段定义](../../DATASET.md)*
