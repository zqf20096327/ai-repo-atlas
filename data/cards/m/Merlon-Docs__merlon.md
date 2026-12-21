# Merlon-Docs/merlon

⭐ 20 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Merlon-Docs/merlon) · [官网](https://merlon-docs.github.io/merlon/) · 组织维护

**给软件项目提供 Agent 可维护、可校验的文档系统技能**

Merlon Docs（前身为 MDCP）以 Agent Skill 加 merlon CLI 的形式交付一套文档系统：项目文档存储为小型、经过校验的 Markdown shard，与源码同库存放；Agent 按 shard 逐个读写，并在改动代码前先更新对应 shard。merlon check 在 CI 中校验孤立 shard、内部链接、编译输出等门禁，merlon compile 生成单文件指南或 README。文档内容的准确性由人与 Agent 在评审环节负责，工具本身不校验事实。MIT 许可，通过 skills.sh 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文档以小型 Markdown shard 存放于源码旁，Agent 一次读取一个 shard
- merlon check 在 CI 校验链接、路径、索引与编译输出
- merlon compile 可生成 README、单文件指南或接入下游站点生成器
- 通过 npx skills add 安装并经 AGENTS.md 接入为项目政策

## 适用场景

- 让团队与 Agent 长期共同维护 spec、ADR、runbook 和 API 文档
- CI 中拦截孤立 shard 与断链，防止改代码不改文档
- 从 shard 编译生成供评审的单文件指南

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **Merlon Docs** is a **documentation system** delivered as an Agent Skill plus a small compile/check toolchain. It i
> L11: Instead of putting every architecture note and spec into one file, Merlon Docs stores that intent as small, validat

## 星数曲线

```mermaid
xychart-beta
    title "Merlon-Docs/merlon 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-22 20 → 2026-12-21 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `9abc0772a91d` · [字段定义](../../DATASET.md)*
