# virastack/start

⭐ 102 · TypeScript · MIT · 推送 2026-11-20 · [GitHub](https://github.com/virastack/start) · [官网](https://virastack.com/start) · 个人维护

**为 Next.js/TanStack Start 项目生成脚手架并配置 AI 编码规则**

交互式命令行脚手架工具：一键创建 Next.js 或 TanStack Start 项目模板，内置状态管理（TanStack Query、Zustand）、表单（React Hook Form、Zod）、测试（Vitest、MSW）等技术栈。创建过程中询问用户使用的 AI 编码工具（Claude Code、Cursor），并通过 @virastack/ai 为其写入架构规则、AGENTS.md 与设计技能文件；也可选择 none 仅生成通用规则。支持可选模块（users、auth、cart 等）的添加与移除，提供土耳其语提示与非交互模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 交互式 CLI 生成预配置架构的 Next.js/TanStack Start 项目
- 为 Claude Code/Cursor 写入架构规则、AGENTS.md 与三个设计技能
- 模块化添加/移除功能模块（users、auth、cart、checkout 等）
- 支持 pnpm/npm/yarn/bun 四种包管理器与 --skip-install 离线路径

## 适用场景

- 快速初始化带类型安全与测试设施的前端项目
- 让 AI 编码助手从一开始遵循团队技术栈规则
- 按需向现有项目添加表单、地址、密码等模块

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L7: *Scaffolding CLI for Next.js and TanStack Start: ViraStack tools and AI rules in one command*
> L22: - **Built-in AI Protocols:** Asks which AI coding tools you use (Claude Code, Cursor) and sets up **ViraStack AI** 
> L52: Select none to get plain rules in `.agents/rules/` that any agent can read through `AGENTS.md`.

## 星数曲线

```mermaid
xychart-beta
    title "virastack/start 星数(近 6 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-20", "2026-12-02"]
    y-axis "stars" 101 --> 105
    line [104, 103, 104, 103, 102, 102]
```

2026-10-30 104 → 2026-12-02 102（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `609cc23114d9` · [字段定义](../../DATASET.md)*
