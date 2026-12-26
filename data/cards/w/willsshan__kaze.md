# willsshan/kaze

⭐ 73 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/willsshan/kaze) · 个人维护 · 中文 README

**个人桌面 AI 代理：记忆存为你自己的 Markdown 文件**

一款运行在个人电脑上的桌面代理应用，可在一次对话中读取生产服务器日志、编辑本地代码、检查数据库变更影响行数，并操作浏览器与桌面 GUI。记忆以纯 Markdown 文件保存在用户自有的笔记文件夹（可复用 Obsidian vault），聊天与索引均存本地，仅将所需片段发送给用户选择的模型提供方。内置安全护栏：生产环境标记、只读事务、数据库变更 dry-run、红线操作需输入名称确认、密钥掩码与操作日志。支持多代理、群聊协作编排、Git/PR 流程与定时任务。界面当前仅中文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 记忆以纯 Markdown 存放在用户自有文件夹，可随时脱离使用
- 生产服务器与数据库操作护栏：dry-run、行数校验、红线确认、密钥掩码
- Browser Use 经 CDP 复用已有浏览器，Computer Use 操作桌面 GUI 应用
- 多代理与群聊 Lead 编排（DAG 步骤、独立评审者、Git worktree 隔离）

## 适用场景

- 对照生产日志与本地代码排查线上故障并就地修复
- 查看将影响哪些行后再批准数据库变更
- 让代理操作浏览器导出数据、向桌面应用录入报告
- 为生活/工作/写作分别维护互不可见记忆的多个代理

## 场景标签

`AI 助手` `GUI 自动化` `知识库管理` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  A desktop agent for your own computer: one conversation can read a production server's logs, edit the local code, c
> L20: - **Memory is plain Markdown in your folder.** It lives in a folder you own (a new one, or your existing Obsidian v
> L21: - **Your data stays on your computer.** Chats, indexes, memory and usage are stored locally. Only the snippets a co

## 星数曲线

```mermaid
xychart-beta
    title "willsshan/kaze 星数(近 6 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 66 --> 87
    line [84, 86, 67, 72, 73, 73]
```

2026-12-19 84 → 2026-12-26 73（-11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `646bd7bf1ed8` · [字段定义](../../DATASET.md)*
