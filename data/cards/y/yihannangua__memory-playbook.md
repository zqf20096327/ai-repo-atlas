# yihannangua/memory-playbook

⭐ 3 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/yihannangua/memory-playbook) · 个人维护 · 中文 README

**给 AI 编程助手的项目记忆库规范，跨会话/跨工具续上下文**

一套以文档为主的规范仓库：在项目根目录建 .obsidian-vault/ 笔记库，把项目知识拆成 20–30 个 Markdown 小文件并用双向链接组织，AI 每次任务按需读 2–3 篇重建上下文、完成后写回。附 AGENTS.md 统一入口与两个可选零依赖 Python 脚本（多对话任务登记/租约/乐观锁、总控任务区生成）。通过 skill 方式由 AI 初始化与升级，声明不绑定任何单一工具，隐私部分与项目数据分离存放。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Markdown 记忆库 + AGENTS.md 统一入口，换 agent 读同一份 vault
- 可选 Python 脚本提供任务登记、认领租约与修订号乐观锁
- skill 化初始化与升级流程，含 CHANGELOG 不兼容变更标记
- 零依赖：不装 Obsidian、不装插件

## 适用场景

- 新开对话不用重讲项目背景和架构
- 从 Codex 换到 Claude Code 等其他助手时接续进度
- 多对话并行开发时防止互相覆盖和重复开工

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: 每次开新对话，AI 都不记得这个项目干到哪、为什么这么设计、踩过哪些坑，你得重新交代一遍。这个仓库把"重讲"变成一次性投入：在项目根目录建一个 `.obsidian-vault/` 笔记库，把项目知识拆成 20–30 个小 mark
> L7: 以文档为主，另附两个零依赖的 Python 脚本（可选）：不装 Obsidian，不装插件。任何能读写文件的 AI 助手都能用——Claude Code / Codex / Cursor / Copilot / Windsurf /
> L9: 记忆是项目里的普通 Markdown 文件，不属于任何一家工具：今天用 Codex，明天换 DSH 或 Claude Code，读的都是同一份 vault。

## 星数曲线

```mermaid
xychart-beta
    title "yihannangua/memory-playbook 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-19 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `dd280f604afb` · [字段定义](../../DATASET.md)*
