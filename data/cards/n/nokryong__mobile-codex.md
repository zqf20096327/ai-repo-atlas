# nokryong/mobile-codex

⭐ 94 · Java · GPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/nokryong/mobile-codex) · 个人维护

**Android 上的 Codex 独立客户端，可在同一聊天中协作 Claude/Gemini**

围绕 Codex app-server 构建的独立 Android 客户端，内置 Codex 的 Android 移植、Python、Node.js 与 Git，无需 Termux 或 PC 服务器。用户以 ChatGPT 账号登录后，在设备上运行 Codex 进程与文件/命令工具，进行项目聊天、代码编辑、Git diff 审查；可在同一对话中邀请 Claude 与 Gemini（Antigravity）作为参与者，并支持语音对话（Codex Live）、插件/技能/MCP 配置与配额用量展示。需要 ARM64、Android 10+ 设备及可使用 Codex 的账号，推理需联网。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 Codex Android 移植与 Python/Node.js/Git 运行时，无需 Termux 或 PC 服务器
- 同一聊天中邀请 Claude 与 Gemini（Antigravity），支持逐参与者模型与权限设置
- Codex Live 语音对话：语音下达项目指令并听取结果，支持 25 种声音
- 本地文件浏览编辑、Git 状态与 diff 审查、插件/技能/MCP 服务器配置

## 适用场景

- 在 Android 设备上直接使用 Codex 账号进行项目聊天与代码修改
- 在移动端让 Codex、Claude、Gemini 在同一对话中协作
- 通过语音向 Codex 下达项目工作指令并听取结果
- 在手机上浏览/编辑项目文件并审查 Git 变更

## 场景标签

`多智能体` `语音 Agent` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L23: **Use Codex on Android and invite Claude and Gemini (Antigravity) into the same chat.**
> L25: Mobile Codex is an independent Android client built around the Codex app-server. It bundles an Android port of Code
> L135: You need an **ARM64 device running Android 10 or later**, an up-to-date Android System WebView, internet access, a

## 星数曲线

```mermaid
xychart-beta
    title "nokryong/mobile-codex 星数(近 21 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-07"]
    y-axis "stars" 47 --> 98
    line [51, 66, 68, 69, 70, 71, 74, 75, 76, 78, 79, 80, 81, 83, 86, 89, 90, 91, 93, 94, 94]
```

2026-11-07 51 → 2026-12-07 94（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `6b0629a2d23d` · [字段定义](../../DATASET.md)*
