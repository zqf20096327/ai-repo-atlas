# hansololz/autowright

⭐ 29 · Python · MIT · 推送 2026-11-26 · [GitHub](https://github.com/hansololz/autowright) · [官网](https://autowright.ai) · 个人维护

**用自然语言描述任务、AI 生成脚本并定时执行的桌面自动化应用**

面向 macOS 和 Windows 的开源桌面自动化应用：用户用英文描述周期性任务，由外部 agent（Claude Code、Codex、Gemini CLI、OpenCode）将其写成 Python 脚本与 YAML 清单，本地 cron 式调度器随后在用户机器上按触发器运行。AI 仅在编写或编辑任务时参与，不接触执行过程。每个任务的批准编辑形成新版本，草稿隔离运行，任务间保留状态并可回滚快照。提供 CLI、任务市场、导出导入，机密存于系统密钥库，数据默认不出本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自然语言描述任务，agent 生成 Python 脚本 + YAML 清单后本地定时执行
- 每次批准编辑形成新版本，草稿隔离运行，支持快照回滚
- 任务以 YAML+Python 文件形式存于磁盘，机密存 OS 密钥库
- 提供完整 CLI 与可发布/安装共享任务的市场

## 适用场景

- 每个工作日定时拉取日程并推送到 Discord 频道
- 把重复的手工桌面操作写成定时脚本自动执行
- 在无头机器上通过 CLI 管理定时自动化任务

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Autowright is an open-source desktop automation app for macOS and Windows. You describe a
> L10: machine from then on. The AI is only involved when you write or edit a task. It never
> L11: touches a run.

## 星数曲线

```mermaid
xychart-beta
    title "hansololz/autowright 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-02"]
    y-axis "stars" 27 --> 30
    line [28, 29, 29]
```

2026-12-03 28 → 2027-01-02 29（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `125a522d29cb` · [字段定义](../../DATASET.md)*
