# MaxDisplayName/dsh-my-projects

⭐ 3 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/MaxDisplayName/dsh-my-projects) · [官网](https://www.npmjs.com/package/dsh-my-projects) · 个人维护 · 中文 README

**DSH 插件：集中管理本地项目并联动 Obsidian 笔记与任务看板**

运行在 DeepSeek Harness（DSH）左侧栏的项目管理插件：扫描选定根目录下的项目，读取 package.json、requirements.txt 等清单识别技术栈、版本与代码规模；按 frontmatter 字段自动关联 Obsidian 库中的项目笔记；以 docs/plan/tasks.json 存储任务并通过看板展示依赖关系。内置对话式 AI 助手可读取项目内容、产出需求文档与拆解任务，并向 Codex/Claude 等可读 AGENTS.md 的编程 Agent 移交任务。需系统安装 Node.js，「打开文件夹」仅 Windows 可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取多种语言清单文件自动识别技术栈、版本与语言分布
- 按笔记 frontmatter 的 source-code 字段关联 Obsidian 项目笔记
- 任务看板基于 tasks.json 绘制依赖分层卡片，带短文件锁与自动刷新
- 向 DSH 会话注册 6 个项目工具，并生成 AGENTS.md 协议供外部 Agent 接手

## 适用场景

- 把散落本机的多个项目集中在一个面板里查看技术栈与进度
- 用 Obsidian 笔记与代码仓库建立一一对应的知识库
- 让 AI 拆解任务后交给编程 Agent 逐步执行
- 新建项目时一键生成 README、CHANGELOG 与八类文档骨架

## 场景标签

`AI 助手` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L7: 把散落在本机的项目收进一个面板：自动识别技术栈与版本，联动 Obsidian 笔记，用内置 AI 拆任务，并把任务交给任何会读 `AGENTS.md` 的编程 Agent。
> L25: ### 内置 AI 助手
> L15: 扫描你选定的项目根目录，读取 `package.json`、`requirements.txt`、`pyproject.toml`、`Cargo.toml`、`go.mod`、`pom.xml`、`docker-compose.y

## 星数曲线

```mermaid
xychart-beta
    title "MaxDisplayName/dsh-my-projects 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-17"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-17 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `f6ad8b330c0a` · [字段定义](../../DATASET.md)*
