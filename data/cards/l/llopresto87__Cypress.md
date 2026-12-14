# llopresto87/Cypress

⭐ 140 · Rust · MIT · 推送 2026-12-13 · [GitHub](https://github.com/llopresto87/Cypress) · 个人维护

**给 AI 编码工具安装一套多角色 Agent 工作流规范的种子文件**

一个面向既有 AI 编码工具（Claude Code、opencode、Prime Agent 等）的安装器：向仓库写入指令文件、Markdown 方法文本与少量仅依赖 Python 标准库的脚本，为会话提供按角色划分的专家团队、命名协议和渐进式发现的知识图谱。会话按任务风险分级（T0–T3）决定流程强度，要求先写规格、变更附证据、干净上下文的步骤交给子 Agent。多数机制是对模型的请求而非工具强制；每次会话约有 66 949 字节的常载内容开销，实测单任务多耗约 11% token。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 写入 CLAUDE.md/AGENTS.md 内核文件、.claude/ 目录与 docs/graph/ 知识图谱骨架
- 按风险分级（T0–T3）的协议化工作流，含 architect/tester/reviewer 等子 Agent 角色
- 渐进式披露：会话先读路由索引，仅加载任务所需的图谱节点
- install.sh 仅放置文件，不修改应用源码、.gitignore、git 历史或 CI

## 适用场景

- 在现有仓库中为 AI 编码会话建立规格先行、测试先做的工作流程
- 让多会话共享知识图谱，避免每次重读代码
- 按任务风险控制 AI 编码的流程开销

## 场景标签

`编码 Agent` `知识图谱` · 领域:编码与开发

## 证据(README 行号)

> L5: CYPRESS is an installer that gives the AI coding tool you already use a written way of working on your repository. I
> L11: It is for developers who work in a code repository through a coding harness the installer supports: Claude Code, Pr

## 星数曲线

```mermaid
xychart-beta
    title "llopresto87/Cypress 星数(近 12 点)"
    x-axis ["2026-11-15", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-27", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14"]
    y-axis "stars" 120 --> 141
    line [121, 123, 128, 129, 130, 131, 132, 133, 134, 139, 140, 140]
```

2026-11-15 121 → 2026-12-14 140（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `aeff868c6fc9` · [字段定义](../../DATASET.md)*
