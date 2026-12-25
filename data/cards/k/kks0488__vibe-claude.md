# kks0488/vibe-claude

⭐ 29 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/kks0488/vibe-claude) · [官网](http://aionda.blog) · 个人维护

**为不读代码的 AI 使用者核验 Claude Code 工作结果的插件**

以 Claude Code 插件形式运行：通过 proof gate 强制 Claude 在改动代码后真实运行测试/构建/程序，未通过则打回重试；每次请求前与危险命令前在项目外私有 git 存储做快照，支持 "undo" 恢复；可选接入 OpenAI Codex 作为第二意见只读审查改动（每请求至多两轮）。还包含测试守卫、包名注册表核验、密钥写入拦截、语法检查等防线，整件为单个标准库 Python 文件。需 Claude Code、python3 3.8+ 与 git；Windows 未测试。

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

- proof gate：仅在观察到真实测试/构建/运行通过后才放行结束，管道或分号隐藏的结果不计
- 项目外快照存储 + undo 恢复，7 天保留期的删除回收站
- 可选 Codex CLI 只读第二意见审查，密钥与 .env 文件先行排除
- npm/pnpm/yarn/bun/pip/uv/poetry/cargo 安装包对公共注册表核验

## 适用场景

- 让 Claude Code 改代码而不自己读代码时，核验改动确实测试通过
- AI 会话中误删或改坏文件后用 undo 一键恢复
- 为不可逆操作（数据库重置、强推、删分支）加一道拦截确认

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7:  A Claude Code plugin for people who build with AI but don't read code.
> L77: |Proof gate|Observed check results are logged. When Claude tries to stop after changing code, it is sent back once 
> L132: Claude Code already has plan mode, memory, subagents, `/rewind`, `/code-review` and `/goal`, and projects like sup

## 星数曲线

```mermaid
xychart-beta
    title "kks0488/vibe-claude 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-11-26 29 → 2026-12-25 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `89541f048595` · [字段定义](../../DATASET.md)*
