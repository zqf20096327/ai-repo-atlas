# LSUDOKO/Phone-Senses

⭐ 69 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/LSUDOKO/Phone-Senses) · [官网](https://phone-senses.pages.dev) · 个人维护 · 中文 README

**让 Hermes Agent/Claude 经 Termux:API 读取安卓手机的 32 个工具插件**

通过 Termux:API 向 Hermes Agent（0.23+）和 Claude 暴露 32 个手机能力工具：读取通知、SMS、银行/UPI 短信账目、来电信息、查找手机、电池、剪贴板、通话与拍照等。附带防诈 tripwire（phone_scam_guard）将未存来电、屏幕共享应用、OTP 与扣款串联评分并语音报警；用户规则可约束 agent 的每次发送并需指纹批准，OTP 默认隐藏。另有面向家庭的安卓应用（诈骗信息检查、WhatsApp 家人核实，英文/印地语）。以 PyPI 包分发，仅用 Python 标准库。应用尚未上架 Play Store，WhatsApp 助手未上线。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 32 个经 Termux:API 的手机工具（通知、SMS、UPI、查找手机、通话、拍照等）
- scam tripwire 跨信号串联评分（p_scam，clear 至 critical 五级）并语音报警
- 自然语言规则 + 指纹批准 + OTP 隐藏 + 篡改可见回执
- 同一套工具以 MCP server 形式供 Claude Code/Claude Desktop 使用

## 适用场景

- 让手机上的 AI 助手读取通知、短信和账单信息
- 在诈骗电话进行中实时识别并提醒本人和家人
- 管理 agent 的发送行为：超 200 卢比先询问、夜间禁付款等规则
- 丢失手机时定位、响铃或朗读消息

## 场景标签

`AI 助手` `网络安全` · 领域:对话与助手

## 证据(README 行号)

> L3:  Give Hermes Agent and Claude the senses of your own Android phone.
> L11:  32 tools
> L42: - **Works with Claude too.** The same tools as an MCP server: Claude Code plugin, Claude Desktop, and

## 星数曲线

```mermaid
xychart-beta
    title "LSUDOKO/Phone-Senses 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09"]
    y-axis "stars" 13 --> 74
    line [18, 46, 59, 68, 69, 69]
```

2026-11-30 18 → 2026-12-09 69（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `dba33b7ade88` · [字段定义](../../DATASET.md)*
