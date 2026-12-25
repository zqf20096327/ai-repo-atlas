# LSUDOKO/Phone-Senses

⭐ 68 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/LSUDOKO/Phone-Senses) · [官网](https://phone-senses.pages.dev) · 个人维护

**经 Termux:API 让 Hermes/Claude agent 读取 Android 手机通知、短信与防骗工具集**

提供 32 个工具，通过 Termux:API 让 Hermes Agent 与 Claude（MCP server 形式）读取 Android 手机的通知、短信、通话、电池、位置等能力，支持发送审批、OTP 隐藏与指纹确认。附带面向家庭的 Android 应用，用于检查诈骗消息、向家人核实身份、支付前暂停提示及诈骗追回指引。诈骗剧本覆盖英语、印地语与中文模式。要求 Hermes Agent 0.23+、Python 3.11+，仅用标准库。应用尚未上架 Play Store，WhatsApp 助手未上线。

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

- 32 个工具通过 Termux:API 读取 Android 通知/SMS/通话/位置/电池等
- 同时以 MCP server 形式支持 Claude Code 插件、Claude Desktop 与 claude.ai
- 诈骗绊线联动未存来电、屏幕共享、OTP 与扣款并输出 p_scam 概率分级
-  Plain-language 规则适用所有 agent 工具，发送需指纹批准并留防篡改回执

## 适用场景

- 让 Hermes Agent 读取并操作我的 Android 手机（短信、通知、找手机）
- 家人收到可疑短信或截图时判断是否诈骗并先问亲属
- 在诈骗电话进行中触发警告与支付前暂停
- 追踪银行与 UPI 短信中的账单、订阅与支出

## 场景标签

`AI 助手` `网络安全` · 领域:对话与助手

## 证据(README 行号)

> L3:  Give Hermes Agent and Claude the senses of your own Android phone.
> L11:  32 tools
> L47: - **Works with Claude too.** The same tools as an MCP server: Claude Code plugin, Claude Desktop, and

## 星数曲线

```mermaid
xychart-beta
    title "LSUDOKO/Phone-Senses 星数(近 9 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-15", "2026-12-16", "2026-12-24", "2026-12-25"]
    y-axis "stars" 13 --> 75
    line [18, 46, 59, 68, 69, 70, 69, 68, 68]
```

2026-11-30 18 → 2026-12-25 68（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `98bcfc64ad65` · [字段定义](../../DATASET.md)*
