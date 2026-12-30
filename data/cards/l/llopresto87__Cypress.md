# llopresto87/Cypress

⭐ 156 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/llopresto87/Cypress) · 个人维护

**给 AI 编码工具注入项目记忆、多角色专家流程与知识图谱的 Markdown 种子包**

CYPRESS 是一组加入代码仓库的文件（Markdown 加约二十个仅用标准库的 Python 脚本），用于让 Claude Code、OpenCode、Codex、Prime Agent 等 AI 编码工具跨会话记住项目：首轮会话读取代码并写入相互链接的笔记，后续会话按任务加载所需笔记。它按 T0-T3 分层匹配流程复杂度，为规格、实现、评审、测试分配独立 agent，并要求每项变更附可验证的检查。通过 install.sh 安装，仅复制文件，不引入服务或依赖库；提供可选的 Workspace 桌面应用和参考笔记（Java/.NET/Node.js/Python、EU 法规、ISO 27001）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 渐进式发现的知识图谱：首次会话生成项目笔记，后续按路由脚本加载相关片段
- T0-T3 任务分层流程，规格/实现/评审由独立 agent 分担
- 每项变更须附决定性检查（既有测试、运行、评审或新测试）
- 仅 Markdown 与标准库 Python 脚本，无需注册服务或导入库

## 适用场景

- 在既有仓库中让 AI 编码工具保留项目决策与结构记忆
- 为破坏共享契约或迁移数据的大型改动强制规格与独立评审流程
- 小改动走轻量路径（一次编辑一次检查），避免流程过重

## 场景标签

`知识库管理` `知识图谱` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L18: CYPRESS is a set of files you add to your repository to change that. It works with the tool you already use: Claude
> L22: It also fits the process to the task. Changing a setting takes one edit and one check. A new feature gets a written
> L109: |Agents|Specialists such as `architect`, `implementer`, `tester`, `reviewer` and `security`, all listed in the age

## 星数曲线

```mermaid
xychart-beta
    title "llopresto87/Cypress 星数(近 13 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-28", "2026-12-30"]
    y-axis "stars" 129 --> 158
    line [131, 132, 133, 134, 139, 140, 142, 145, 151, 153, 154, 155, 156]
```

2026-12-01 131 → 2026-12-30 156（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `df7a60e7159e` · [字段定义](../../DATASET.md)*
