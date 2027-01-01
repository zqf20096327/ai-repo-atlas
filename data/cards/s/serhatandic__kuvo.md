# serhatandic/kuvo

⭐ 79 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/serhatandic/kuvo) · [官网](https://www.kuvo.run) · 组织维护

**一台应用统一管理多台机器上的编码 agent 与 bot**

跨 Mac、Windows、Linux 的桌面应用，把用户各台电脑上运行的编码 agent（Claude Code、Codex、Grok Build、Antigravity、OpenCode）与 bot 汇聚到一个界面。每台机器后台运行自己的 Kuvo 进程，持有会话并在应用关闭后继续工作；机器间通过端到端加密的 relay 互联。提供单职责 bot、群聊协作、统一工作队列、变更审查与终端/浏览器视图、凭据保管库（Vault）及技能/服务市场。Rust 编写，支持已有订阅计划、API key 或免费模型接入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多台电脑的 agent 汇聚于一个桌面应用，代码配对添加设备
- 单职责 bot：定时自唤醒、记忆学习、按需通知
- Vault 保管登录凭据与 SSH key，bot 不直接接触明文
- skills（SKILL.md 文件夹）、导入文件与 kuvo:// 链接为公开扩展接口

## 适用场景

- 在多台 Mac/Windows/Linux 机器上集中运行和查看编码 agent
- 把待办工作分派给 bot 并让它们自行跟进
- 让 agent 之间在群聊中协作并汇总结果

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Kuvo runs coding agents and bots on every computer you own, and brings them together in one desktop app.
> L22: - **The agents you already use.** Claude Code, Codex, Grok Build, Antigravity and OpenCode, as their makers built t
> L63: Every computer runs its own Kuvo in the background. It runs the agents installed there, keeps their conversations, 

## 星数曲线

```mermaid
xychart-beta
    title "serhatandic/kuvo 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 76 --> 80
    line [77, 78, 79, 79]
```

2026-12-03 77 → 2027-01-01 79（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `455671ad4947` · [字段定义](../../DATASET.md)*
