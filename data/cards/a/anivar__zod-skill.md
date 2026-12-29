# anivar/zod-skill

⭐ 26 · MIT · 推送 2026-12-25 · [GitHub](https://github.com/anivar/zod-skill) · [官网](https://skills.sh/anivar/zod-skill) · 个人维护

**教 AI 编码代理正确书写 Zod 4/3 模式的技能规则集**

一个面向 AI 编码代理的技能包：以 30 条规则（含错误→正确代码示例）覆盖 Zod 4 的模式设计、解析、错误处理、类型推断与架构边界，并针对仍在使用 Zod 3 的项目提供 27 个 v3 规则文件与映射参考。技能入口会先判断文件使用的 Zod 版本再套用对应规则，附带 15 篇深度参考文档。通过 npx skills add 安装，兼容 Claude Code、Cursor、Codex、Windsurf 等代理环境；每个代码块经编译与运行时测试校验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 30 条规则跨 9 个类别，每条含错误→正确代码示例与判定表
- SKILL.md 入口按文件 import 与安装版本自动区分 Zod 4 / Zod 3
- 27 个 v3 规则文件为 Zod 3 项目提供对应写法
- 全部代码块对固定版本编译并通过运行时行为测试

## 适用场景

- 让编码代理在 Zod 4 项目中避免生成过时的 v3 写法
- 在 Zod 3 老项目中防止代理误用 v4 API
- 为团队统一 Zod 模式设计的最佳实践规则

## 场景标签

`代码生成` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: An AI agent skill for writing, validating, and debugging Zod schemas with modern best practices, for Zod 4 and for p
> L13: 30 rules with incorrect→correct code examples that teach agents Zod 4's actual API behavior, schema design patterns
> L99: ├── SKILL.md                          # Entry point for AI agents; "Which Zod" decides the version per file

## 星数曲线

```mermaid
xychart-beta
    title "anivar/zod-skill 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-26", "2026-12-29"]
    y-axis "stars" 23 --> 27
    line [24, 25, 26, 26]
```

2026-11-30 24 → 2026-12-29 26（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `018cbab09cea` · [字段定义](../../DATASET.md)*
