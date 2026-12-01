# nokryong/mobile-codex

⭐ 91 · Java · GPL-3.0 · 推送 2026-11-27 · [GitHub](https://github.com/nokryong/mobile-codex) · 个人维护 · 中文 README

**在 Android 上独立运行 Codex 编码助手并协同 Claude/Gemini 的客户端**

围绕 Codex app-server 构建的独立 Android 客户端，内置 Codex 的 Android 移植版以及 Python、Node.js 和 Git，无需 Termux 或 PC 服务器。提供按项目的聊天、语音对话（Codex Live，25 种语音）、文件管理、Git 差异检查、插件/技能/MCP 配置、多 ChatGPT 账户切换与额度图表。可在同一聊天中邀请 Claude 与 Gemini (Antigravity) 作为参与者，各自设置模型与权限。需要 ARM64、Android 10+ 设备及可使用 Codex 的账户；非 OpenAI 官方应用，推理需联网。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 Android 版 Codex 运行时与 Python/Node.js/Git，无需 Termux 或 PC 服务器
- 同一聊天中邀请 Claude 与 Gemini (Antigravity) 协同回复，支持提及指定与逐参与者设置
- Codex Live 语音对话，后台运行与 25 种语音选择
- 文件管理、Git 差异检查、MCP/插件/技能配置与多账户本地保存

## 适用场景

- 在手机上通过语音向 Codex 下达项目指令并听取结果
- 移动设备上浏览、编辑项目文件并检查 Git 变更
- 让 Claude、Gemini 与 Codex 在同一对话中协作完成编码任务
- 在多台设备/账户间用 JSON 文件迁移项目信息

## 场景标签

`编码 Agent` `多智能体` `语音 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L25: Mobile Codex is an independent Android client built around the Codex app-server. It bundles an Android port of Code
> L91: - **Invite agents:** Add Claude and Gemini (Antigravity) from the composer. Participants read the shared conversati

## 星数曲线

```mermaid
xychart-beta
    title "nokryong/mobile-codex 星数(近 23 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 47 --> 95
    line [56, 57, 58, 60, 51, 66, 68, 69, 70, 71, 74, 75, 76, 78, 79, 80, 81, 83, 86, 89, 90, 91, 91]
```

2026-10-29 56 → 2026-12-01 91（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `24f4b996b88c` · [字段定义](../../DATASET.md)*
