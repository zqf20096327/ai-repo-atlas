# nokryong/mobile-codex

⭐ 109 · Java · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/nokryong/mobile-codex) · 个人维护

**安卓端 Codex 客户端：设备上运行编码代理并协作 Claude/Gemini**

面向 Android 的独立 Codex 客户端，APK 内打包 Codex app-server、Git、Python 和 Node.js，无需 PC 服务器或 Termux 即可在设备上运行编码任务。支持连接 ChatGPT 账号发起会话、邀请 Claude 与 Gemini（Antigravity）作为多代理参与者并用 @ 提及、文件搜索与编辑、Git 差异对比与暂存/回滚、Codex Live 语音交互；可选下载 Arch Linux ARM 环境供 Claude/Antigravity 使用。分发方式为 ARM64 APK，要求 Android 10+，更新经 SHA-256 与签名校验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- APK 内置 Codex app-server、Git、Python 与 Node.js，本地执行文件与命令工具
- 多代理协作：@codex/@claude/@gemini/@all 提及，队列可暂停、编辑、重排
- Codex Live 语音交互与本地文件/Git 审查工具（差异对比、hunk 级暂存与回滚）
- 可选按需安装 Arch Linux ARM 开发环境（约 152 MB 根文件系统）

## 适用场景

- 在手机上直接运行 Codex 编码任务而不用开 PC 或 Termux
- 让 Claude、Gemini 与 Codex 在同一项目会话中协作并审查改动
- 移动端查看与回滚 Git 变更、搜索编辑项目文件
- 通过语音向代理下达项目指令并听取结果

## 场景标签

`多智能体` `语音 Agent` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: Run Codex on Android, invite Claude or Gemini to the conversation, and review changes in the same project. The APK b
> L11: > Mobile Codex is an independent client. OpenAI does not publish this app. Codex requests require internet access a
> L76: Add Claude or Gemini (Antigravity) from **+ → Invite agents**. They read the conversation so far. Without a partici

## 星数曲线

```mermaid
xychart-beta
    title "nokryong/mobile-codex 星数(近 20 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 75 --> 112
    line [78, 79, 80, 81, 83, 86, 89, 90, 91, 93, 94, 95, 100, 102, 104, 106, 107, 108, 109, 109]
```

2026-11-20 78 → 2026-12-19 109（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `42124a379d81` · [字段定义](../../DATASET.md)*
