# Till3005/devin-pstack

⭐ 55 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Till3005/devin-pstack) · 个人维护

**将 Lauren Tan 的 pstack 工程技能集移植到 Devin 的插件**

非官方社区移植项目：把 Lauren Tan 面向 Cursor 的 60 个 pstack agent 技能改写为 Devin 可用形态，含 63 个技能、2 个子代理配置与 25 个 playbook，覆盖子代理扇出、对抗性评审、文案去 slop、PR 看护与本地会话回溯等。提供 Desktop/CLI/Cloud/Webapp 四种安装面，本地安装后技能以斜杠命令形式在会话内直接可用。依赖 Devin 运行时的 hook 机制，README 明确 hook 为 fail-open、不构成安全边界；Windows 平台覆盖是声明的能力缺口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 63 个技能 + 2 个子代理配置 + 25 个 playbook
- Desktop 上全本地运行：worktree 隔离、launchd 无头会话、Docker/seatbelt 隔离
- 默认开启的密钥脱敏 hook（PEM/AKIA/JWT/Bearer 等模式）
- sticky 路由 hook 使 /poteto-mode 在上下文压缩后仍保持激活

## 适用场景

- 在 Devin 会话中使用 Lauren Tan 风格的子代理协作与验证流程
- 无人值守的 overnight PR 跟进与合并推进
- 对 diff 做多角度对抗性评审并清理 agent slop

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L20: pstack is Lauren Tan (@poteto)'s public set of agent skills for Cursor — 60 skills encoding how she works: fan-out 
> L22: **devin-pstack is not a find-and-replace port.** In a Cloud session it uses cloud-native tools unchanged. On Devin 
> L48: Pick your surface. Every path is zero-config after install: skills appear as bare slash commands (`/swarm`, `/potet

## 星数曲线

```mermaid
xychart-beta
    title "Till3005/devin-pstack 星数(近 12 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 36 --> 56
    line [37, 40, 42, 43, 44, 45, 50, 52, 53, 54, 55, 55]
```

2026-12-04 37 → 2026-12-26 55（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `1cc853ddb228` · [字段定义](../../DATASET.md)*
