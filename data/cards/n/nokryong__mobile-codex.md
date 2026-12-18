# nokryong/mobile-codex

⭐ 109 · Java · GPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/nokryong/mobile-codex) · 个人维护

**在 Android 设备上运行 Codex 并协作多 agent 的客户端**

独立的第三方 Android 客户端，打包了 Codex app-server、Git、Python 与 Node.js，无需 Termux 或 PC 服务器即可在设备上运行 Codex。支持邀请 Claude 与 Gemini 参与同一对话，用 @ 提及指定参与者；提供文件搜索与编辑、Git diff 审查与 worktree 比较、Codex Live 实时语音、可选的 Arch Linux ARM 环境以使用官方 Linux CLI、插件/Skill/MCP 扩展。需 ChatGPT 账号登录且 Codex 请求需联网；Claude/Antigravity 需可选 Linux 环境与对应 provider 登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- APK 打包 Codex app-server、Git、Python 与 Node.js，无需 PC 服务器或 Termux
- 邀请 Claude/Gemini 加入对话，@ 提及路由回复
- Git 对比审查（unified/并排）、worktree 比较、编辑器与终端内查找
- Codex Live 实时语音；可选下载 Arch Linux ARM 环境切换官方 Linux ARM64 CLI

## 适用场景

- 在 Android 手机/平板上直接与 Codex 讨论并修改项目代码
- 让 Codex、Claude、Gemini 在同一会话中协作并审查变更
- 通过语音对话下达项目指令并听取结果
- 在无 PC 的场景下进行 Git 审查与文件编辑

## 场景标签

`多智能体` `语音 Agent` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: Run Codex on Android, invite Claude or Gemini to the conversation, and review changes in the same project. The APK b
> L11: > Mobile Codex is an independent client. OpenAI does not publish this app. Codex requests require internet access a
> L63: Add Claude or Gemini (Antigravity) from **+ → Invite agents**. They read the conversation so far. Without a partici

## 星数曲线

```mermaid
xychart-beta
    title "nokryong/mobile-codex 星数(近 20 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 73 --> 112
    line [76, 78, 79, 80, 81, 83, 86, 89, 90, 91, 93, 94, 95, 100, 102, 104, 106, 107, 108, 109]
```

2026-11-19 76 → 2026-12-18 109（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `497830f56683` · [字段定义](../../DATASET.md)*
