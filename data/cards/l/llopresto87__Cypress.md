# llopresto87/Cypress

⭐ 153 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/llopresto87/Cypress) · 个人维护

**给 AI 编码工具注入多角色专家方法与知识图谱的种子安装器**

CYPRESS 是一个安装器：向开发者现有仓库复制指令文件、Markdown 方法文档和约二十个仅依赖标准库的 Python 脚本（需 Python 3.14+）。它不是被导入的库、服务或模型。安装后，用户在 Claude Code、opencode、Prime Agent、Codex CLI 等工具会话中粘贴一条入口提示，首个会话读取仓库构建知识图谱；此后每次会话按路由脚本只加载所需笔记、按 T0-T3 分级定流程、先写规范再写代码、把需干净上下文的步骤交给独立 agent。工具侧仅对部分环节做强制检查。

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

- 向任意仓库以纯文件方式安装，作用于已使用的 AI 编码工具
- 路由脚本按任务关键词选择知识图谱笔记，控制上下文消耗
- T0-T3 任务风险分级，T3 全流程交由干净上下文 specialist agent
- growth-audit.py 审计首个会话是否实际完成图谱构建

## 适用场景

- 让多个 AI 编码会话复用同一套项目笔记与工作顺序
- 控制每次会话的上下文读取量，避免反复重读代码
- 按任务风险决定流程严格程度，小改动不跑完整流程

## 场景标签

`Agent 框架` `编码 Agent` `知识库管理` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L16: CYPRESS is an installer for the AI coding tool you already use. It copies three kinds of file into the repository: 
> L63: It is for developers who work in a code repository through a coding harness. Claude Code, opencode (OpenCode 2), Pr
> L67: It is not for someone who does not use an AI coding tool, because nothing in the install acts until a session in th

## 星数曲线

```mermaid
xychart-beta
    title "llopresto87/Cypress 星数(近 12 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-27", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 127 --> 155
    line [129, 130, 131, 132, 133, 134, 139, 140, 142, 145, 151, 153]
```

2026-11-24 129 → 2026-12-23 153（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `70cd319fe27a` · [字段定义](../../DATASET.md)*
