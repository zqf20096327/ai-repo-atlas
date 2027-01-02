# labboy0276/OPlang

⭐ 3 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/labboy0276/OPlang) · 个人维护

**为 AI 编写而设计的编程语言与 Web 框架，编译器审查 AI 代码**

OPlang 同时提供编程语言与 Web 框架：用户描述应用需求（含权限规则），由 AI（如 Claude Code）编写 .opl 代码，编译器强制检查安全规则——缺 `for user` 的数据库查询、未声明的外部调用等会被拒绝编译并给出修复提示。代码编译为 Rust 生成单个原生可执行文件，内置账户权限、PostgreSQL 数据访问、页面/API、实时更新、后台任务与部署命令。声明为 Early preview，未经生产使用与安全专家独立审查，要求仅使用测试数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 编译器即审查者：拒绝缺少权限约束的查询并解释修复方法
- `oplang explain` / `oplang changes` 输出访问关系与版本行为差异
- 一条命令部署到自有服务器，含 HTTPS、无停机更新与加密备份
- 附带 AGENTS.md/GUIDE.md 等供 AI 阅读的文档

## 适用场景

- 让 AI 按自然语言描述生成带权限控制的网站
- 审计 AI 生成应用中谁能读写哪些数据
- 自托管部署小型 Web 应用（如社团场地预订）

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L9: OPlang is a programming language and web framework for building web apps with AI. Describe the app you want, includi
> L109:  `AGENTS.md` came with the folder. It tells the AI how to learn OPlang, to check its work after every change, and 
> L179: `.opl` files → the OPlang compiler checks them → Rust → one native program. `oplang` checks and explains programs 

## 星数曲线

```mermaid
xychart-beta
    title "labboy0276/OPlang 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `a834a806fede` · [字段定义](../../DATASET.md)*
