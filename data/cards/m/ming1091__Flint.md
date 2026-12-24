# ming1091/Flint

⭐ 79 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/ming1091/Flint) · 个人维护 · 中文 README

**本地优先的个人 AI skills 资产管理器：统一管理与部署技能**

Flint 将多个 agent 所使用的 skills 集中到本地文件系统管理：提供统一打标、搜索过滤、去重，并通过 symlink 或复制将 skills 部署到 agent 与项目目录。核心理念是数据主权——skills 仅为本地磁盘上的 SKILL.md 普通文件与目录，无云端、无账号、无遥测；标签以 frontmatter 的 tags 字段写入，与 git 版本管理兼容。安装方式为 npm 包，含 Library 与 Agents 两个功能模块及 Health 页面。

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

- 集中管理 skills：统一打标、搜索过滤、去重
- 通过 symlink 或复制部署到 agent 与项目目录
- 标签写入 SKILL.md frontmatter tags 字段，40+ 工具原生读取
- 无云端、无账号、无遥测，资产为本地普通文件

## 适用场景

- 集中管理分散在多个 agent 中的 skills 资产
- 为技能统一打标并用 git 做版本管理
- 将去重后的 skills 一次性部署到多个 agent 目录

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: A local-first personal AI skills asset manager: your files, your assets, never locked in.
> L9: Flint (`local-skills-hub`) centralizes the skills used by all of your agents. It provides unified tagging, filtering
> L38: - **Stay close to the open ecosystem.** Tags are written as a top-level `tags` field in the frontmatter of each `SK

## 星数曲线

```mermaid
xychart-beta
    title "ming1091/Flint 星数(近 8 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 20 --> 84
    line [25, 31, 28, 37, 41, 71, 79, 79]
```

2026-12-17 25 → 2026-12-24 79（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `c4655bd6c976` · [字段定义](../../DATASET.md)*
