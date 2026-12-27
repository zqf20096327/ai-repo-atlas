# mhngu23/research-partner-agent

⭐ 21 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/mhngu23/research-partner-agent) · 个人维护

**自托管 AI 论文审阅机器人，接 Discord/Slack/Teams/CLI**

基于 Claude Agent SDK 构建的自托管研究伙伴机器人：部署在个人或团队的一台电脑上，接入课题组已使用的 Discord、Slack、Microsoft Teams 或命令行渠道。成员在频道线程中发送 PDF、docx、LaTeX 或 GitHub 链接，机器人执行审阅、复审、摘要、写作检查、参考文献核查等任务，并在线程内跟进讨论。安全机制包括任务结束后删除论文副本、按策略限制文件写入与外发、每个观点须标注论文中的位置。需 Python 3.12+ 和本机 Claude 登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 类任务：审阅、复审、摘要、写作检查、参考文献核查、线程内讨论
- 接入 Discord、Slack、Microsoft Teams 与 CLI 四种渠道
- 安全策略：任务结束删除论文副本、禁止外发到网址、观点须定位到论文位置
- 支持 PDF、docx、LaTeX 源码 zip 及公开/私有 GitHub 链接输入

## 适用场景

- 在课题组频道里发论文草稿，线程内收取审阅意见并分配修改
- 给合著者生成带数字和位置的一页摘要
- 修改后再发新版本，查看哪些问题已解决
- 独立研究者随时向机器人提交章节获取细致读者反馈

## 场景标签

`科研工具` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5:  Built on the Claude Agent SDK
> L62: |**Review**|Major and minor issues, writing, figures, references and questions, each with its location in the paper
> L83: You need Python 3.12 or newer and Claude Code logged in on the PC.

## 星数曲线

```mermaid
xychart-beta
    title "mhngu23/research-partner-agent 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 18 --> 22
    line [19, 21, 21]
```

2026-12-25 19 → 2026-12-27 21（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `4384a455c2fd` · [字段定义](../../DATASET.md)*
