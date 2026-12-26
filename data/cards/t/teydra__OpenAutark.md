# teydra/OpenAutark

⭐ 64 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/teydra/OpenAutark) · [官网](https://openautark.com) · 个人维护

**本地运行的开源 AI 团队桌面应用：管理者分派专家 agent 并行干活**

基于 Electron 的桌面应用，用户给一个目标后由 manager agent 把任务分派给多个专家 agent 并行执行（研究、起草、评审后汇总），报告结果到聊天窗口。支持安排定时任务、浏览网页、打开本机应用与操作文件（需用户授权），支持聊天或实时通话交互。模型接入方式包括通过 Codex 使用 ChatGPT 订阅、通过 Claude Code 使用 Claude 订阅、自有 API key 或本地模型。提供 Windows/macOS/Linux 安装包与 Android/iPhone 配套客户端，Apache-2.0 许可，计划另出付费企业版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- manager 将目标拆解为清单并分派给专家 agent 并行工作
- 经授权后 agent 可操作本机：浏览网页、打开应用、处理文件
- 通过本地 API 读写聊天、任务与记忆并启动工作，无需额外服务
- 两种安全模式：Trust AI 全放权与 Secure 按能力逐项开关

## 适用场景

- 给一个目标让多个 agent 并行完成产品发布等任务
- 定时安排例行工作让 agent 在电脑开机时自动执行
- 用自己的订阅或本地模型驱动 agent 团队

## 场景标签

`多智能体` `AI 助手` `GUI 自动化` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Give a goal to an AI team on your own PC. Your manager hands work to specialists and reports back in chat.**
> L14: **Free and open source (Apache-2.0).** No Autark subscription. Use your ChatGPT plan through Codex, a paid Claude p
> L163: |`apps/desktop/`|The Electron desktop app (TypeScript): agent runtime, UI, and the skills, prompts and modes it sh

## 星数曲线

```mermaid
xychart-beta
    title "teydra/OpenAutark 星数(近 12 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-24", "2026-12-26"]
    y-axis "stars" 40 --> 66
    line [42, 43, 44, 43, 53, 56, 57, 58, 59, 61, 62, 64]
```

2026-11-30 42 → 2026-12-26 64（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `042c42ec0305` · [字段定义](../../DATASET.md)*
