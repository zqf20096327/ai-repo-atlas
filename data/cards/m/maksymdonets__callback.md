# maksymdonets/callback

⭐ 12 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/maksymdonets/callback) · 个人维护

**在 Claude Code 等 agent 里跑求职全流程的 Markdown 工作流**

以 Markdown 指令与纯标准库 Python 工具构成的求职流程包：克隆后在 Claude Code、Codex、Copilot、Cursor、Gemini CLI 中打开并输入 start，agent 按阶段执行 CV/LinkedIn 审查、职位搜索与打分、投递、跟进、面试准备、offer 对比与周复盘。所有记录存于本地 my/ 目录与 CSV tracker，输出漏斗与渠道诊断；未配置浏览器/邮件时只准备内容不提交。自动化分 prepare/confirm/delegate 三档，默认每批需用户确认。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 CV 审查到 offer 收尾的 12 个阶段与 18 条 job-* 命令
- 指令为 Markdown、工具仅用 Python 标准库，无需安装依赖
- 本地 my/ 目录存放个人数据并排除出 git 提交
- 按 3800 万投递的基准数据组织四类投递渠道并逐渠道计量

## 适用场景

- 让 agent 逐日执行求职：找职位、写申请、跟进招聘方
- 让 agent 按评分标准审查并改写 CV 和 LinkedIn 资料
- 用 CSV tracker 统计各投递渠道的回复漏斗并做诊断

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **An AI agent that runs your job search with you, from the CV review to the signed offer.**
> L7: It runs in Claude Code, Codex, GitHub Copilot, Cursor and Gemini CLI. Nothing to install: the instructions are Markd
> L145: Python 3.9 or newer, standard library only.

## 星数曲线

```mermaid
xychart-beta
    title "maksymdonets/callback 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 4 --> 13
    line [5, 6, 7, 8, 9, 11, 12, 12]
```

2026-12-03 5 → 2026-12-13 12（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `a6adc436446a` · [字段定义](../../DATASET.md)*
