# itsfutsy/OmegaStar

⭐ 24 · Rust · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/itsfutsy/OmegaStar) · [官网](https://abramindustries.com/#omega-star) · 个人维护

**围绕 Claude Code 组织 AI 员工与流程的个人公司桌面应用**

一个桌面应用（Rust/Tauri 构建），在你已安装的 Claude Code（或 Codex CLI）之上提供“AI 员工”管理：按组织架构雇佣角色、对话式布置任务、把重复工作固化为可编辑可撤销的技能、维护定时例程与收件箱审批。员工默认以 claude -p 在本机你的登录下后台运行，无沙箱；手机端通过扫码配对并端到端加密通知。提供 macOS/Windows/Linux 安装包，AGPL-3.0 许可，状态为 alpha，手机应用需订阅。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 以组织架构管理 AI 员工、经理与真实同事，含雇佣审批流程
- 对话纠错自动更新为可 diff、可撤销的技能（Agent Skills 格式）
- 定时例程、统一收件箱、一次批准/永久允许的权限控制
- 扫码配对手机应用，端到端加密通知

## 适用场景

- 把每周例报、客服晨间邮件等重复工作交给 AI 员工定时完成
- 已有 Claude Code 习惯、想在此基础上组建虚拟团队的个人创业者
- 用手机批准 AI 员工的工具请求并随时沟通

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L22: By default, each AI employee runs Claude Code in the background (`claude -p`) under your login. After setup you can
> L68: - **Runs under your login.** Employees use Claude Code or Codex on your computer. You can change the default in Set

## 星数曲线

```mermaid
xychart-beta
    title "itsfutsy/OmegaStar 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 18 --> 25
    line [19, 21, 22, 23, 24]
```

2026-11-29 19 → 2026-12-28 24（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `26099c43c683` · [字段定义](../../DATASET.md)*
