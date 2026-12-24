# aoci-spec/aoci-code

⭐ 3,406 · Go · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/aoci-spec/aoci-code) · [官网](www.aoci.ai) · 组织维护 · 中文 README

**给编码 agent 提供持久化 Git 版本化代码库与数据库认知索引**

本地 MCP 服务器 + CLI（Go 编写），由模型为仓库每个文件和数据库表各写一行索引条目，记录职责、关联文件、公共契约与不可推断约束，索引以纯文本存于仓库并随 Git 版本化。Agent 在每个任务开始先读一次 Whole-Index 获得系统全貌，避免反复搜索代码；代码变更后由 MCP 服务器检测并发起条目更新。仅本地运行、只读源码与表结构、不联网、不存储凭据；支持约 50 万行级代码库，首次建索引约每 20 万行耗时一小时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每文件一行的 FRAS 索引条目：职责/必读关联/公共契约/不可推断约束
- 索引随 Git 版本化，可 diff、review、回滚，跨 agent 与会话复用
- 代码索引之外支持 MySQL/PostgreSQL/MongoDB/openGauss/SQLite 表级索引
- 纯本地运行：不联网、不上传、不存储数据库凭据

## 适用场景

- 让 Claude Code/Codex/Cursor 等编码 agent 快速掌握大型代码库全貌
- 接手他人或遗留系统时一步建立项目认知并继续开发
- 切换 agent、换人或新开会话时通过读索引无缝续接
- 为带数据库的项目同时索引代码与表结构给 agent 提供上下文

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A persistent, Git-versioned map of your entire codebase — written by your coding agent, governed by a local MCP se
> L101: **AOCI (AI-Oriented Cognition Infrastructure)** is the method and protocol: a layer between coding agents and soft
> L127: Get AOCI-CODE from the canonical source or use a signed package from GitHub Releases. Before using a prebuilt bina

## 星数曲线

```mermaid
xychart-beta
    title "aoci-spec/aoci-code 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2927 --> 3449
    line [2970, 3038, 3063, 3088, 3103, 3125, 3152, 3181, 3191, 3212, 3223, 3232, 3252, 3278, 3301, 3315, 3317, 3323, 3325, 3331, 3335, 3341, 3343, 3381, 3397, 3406]
```

2026-11-25 2,970 → 2026-12-24 3,406（+436）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `4c63e35add66` · [字段定义](../../DATASET.md)*
