# mhngu23/research-partner-agent

⭐ 22 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/mhngu23/research-partner-agent) · 个人维护

**自托管的论文评审 AI 机器人，接入群聊协作评审**

基于 Claude Agent SDK 的自托管研究协作机器人：用户把论文草稿（PDF/DOCX/TeX/zip/GitHub 链接）发到 Discord/Slack/Teams/Zalo 频道或 CLI，机器人在帖子中返回结构化评审（主要/次要问题、写作、图表、参考文献及位置标注），并支持复审、摘要、写作检查、引用核查与讨论追问。所有评审动作受策略约束：文件留在临时目录、任务结束删除论文副本、每个观点须标注原文位置。需 Python 3.12+ 且本机登录 Claude Code。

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

- 五种任务：Review/Re-review/Summarize/Writing check/Reference check，另有 Discussion 追问
- 接入 Discord、Slack、Microsoft Teams、Zalo 与 CLI 五种连接器
- 针对未发表论文的安全机制：权限白名单、任务结束删除副本、动作策略校验
- Watched papers：仓库有新提交时提示复审、截止日期提醒、周一摘要

## 适用场景

- 把课题组草稿发到群频道，让成员共同阅读和分工修改评审意见
- 独立研究者随时把章节交给机器人获取细致读者视角的反馈
- 新版论文请求复审，查看此前问题是否已修复
- 核查引用文献是否存在且与所述一致

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5:  Built on the Claude Agent SDK
> L62: |**Review**|Major and minor issues, writing, figures, references and questions, each with its location in the paper
> L78: It reads a `.pdf`, a `.docx`, a `.tex` file, a `.zip` of LaTeX source, or a GitHub link, public

## 星数曲线

```mermaid
xychart-beta
    title "mhngu23/research-partner-agent 星数(近 4 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31"]
    y-axis "stars" 18 --> 23
    line [19, 21, 22, 22]
```

2026-12-25 19 → 2026-12-31 22（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `4fe3217edffd` · [字段定义](../../DATASET.md)*
