# angadhn/botference

⭐ 20 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/angadhn/botference) · [官网](https://botference.com) · 个人维护

**让 Claude 与 Codex 两 bot 在本地聊天室协作完成写作/研究/编码任务**

在你自己的电脑上运行一个聊天室：用户、Claude、Codex 三个成员，用户设定目标，bot 互相回答、争论并召唤子 agent 承担较大工作，直到完成或需要用户介入。底层调用用户已安装的 `claude` 与 `codex` CLI，复用现有订阅，二者其一即可启动。包含五个子产品：Council 聊天（浏览器/隧道/终端 TUI）、Discuss 网页批注扩展、LaTeX/Markdown 文档边栏审阅（需 pandoc）、Blygger 博客发布（实验性）、agent 截图与长驻服务工具。属个人项目，部分组件绑定作者的账户与 macOS 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 用户、Claude 与 Codex 同室对话，支持 @claude/@codex/@all 定向发言
- bot 可 summon 子 agent（[ui] 运行 Claude Opus、[logic] 运行 Codex），并有轮数/时长/并行数硬限制
- Discuss 浏览器扩展在任意网页高亮批注并向 bot 提问，导出 Obsidian 笔记
- 文档审阅：bot 在 LaTeX/Markdown 边栏回复，接受修改后写回源文件并 git 提交

## 适用场景

- 同时使用 Claude Code 与 Codex，让两个模型互相检查写作、研究或代码产出
- 阅读网页时高亮段落与 AI 讨论，笔记存入 Obsidian
- 写论文/书籍时在同一页面获得人类与 bot 的边栏批注

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L12: Botference is a chat room on your own computer where you, Claude and Codex
> L18: It uses the `claude` and `codex` command-line tools you already have, so it
> L26: You need Python 3 with the packages in `requirements.txt`

## 星数曲线

```mermaid
xychart-beta
    title "angadhn/botference 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-25 20 → 2026-12-24 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `45024531f90a` · [字段定义](../../DATASET.md)*
