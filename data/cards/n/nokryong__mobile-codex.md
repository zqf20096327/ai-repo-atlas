# nokryong/mobile-codex

⭐ 114 · Java · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/nokryong/mobile-codex) · 个人维护

**安卓端 Codex 独立客户端：本地工具执行+语音+多 agent 协作**

面向 Android 的 Codex 独立客户端，APK 内置打包 Codex app-server、Git、Python 与 Node.js，无需 Termux 或 PC 服务器即可在设备上运行。支持连接 ChatGPT 账户发起对话，邀请 Claude 或 Gemini 作为参与者加入同一项目讨论，提供本地文件搜索/编辑、Git 差异对比、worktree 比较、任务队列管理、活动统计，以及语音通话式的 Codex Live；可选 Linux 环境供部分功能使用。ARM64、Android 10+，APK 安装并带 SHA-256 校验更新机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- APK 打包 Codex app-server、Git、Python、Node.js，设备端直接运行工具
- 可邀请 Claude/Gemini 加入对话，@mention 控制回复者与队列顺序
- Codex Live 语音交互：说话下达项目指令并听取结果
- 本地文件编辑、Git side-by-side 对比、文件恢复副本与聊天导出 Markdown

## 适用场景

- 在手机上直接运行 Codex 处理项目代码而无需 PC 服务器
- 让 Codex、Claude、Gemini 在同一项目中协作讨论并审查改动
- 通过语音向 Codex 下达任务并回听结果
- 在移动设备上浏览、编辑文件并逐块审查 Git 变更

## 场景标签

`编码 Agent` `多智能体` `语音 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: Run Codex on Android, invite Claude or Gemini to the conversation, and review changes in the same project. The APK b
> L84: Add Claude or Gemini (Antigravity) from **+ → Invite agents**. They read the conversation so far. Without a partici

## 星数曲线

```mermaid
xychart-beta
    title "nokryong/mobile-codex 星数(近 19 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 78 --> 117
    line [81, 83, 86, 89, 90, 91, 93, 94, 95, 100, 102, 104, 106, 107, 108, 109, 112, 113, 114]
```

2026-11-24 81 → 2026-12-23 114（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `3e55ae776ee1` · [字段定义](../../DATASET.md)*
