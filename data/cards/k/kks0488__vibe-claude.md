# kks0488/vibe-claude

⭐ 29 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/kks0488/vibe-claude) · [官网](http://aionda.blog) · 个人维护

**为不读代码的 Claude Code 用户提供测试验证与撤销保护**

一个 Claude Code 插件：当 Claude 声称完成任务时，强制其在改动后运行测试/构建，否则打回重试，并在总结行报告真实验证结果。每次请求与风险命令前在项目外私有 git 存储备份，支持 undo 恢复；若安装 Codex CLI，由其只读复核改动（每请求至多两轮）。另含包名校验、密钥写入拦截、语法检查与不可逆操作拦截。通过 Claude Code 插件命令安装，需 python3 与 git。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Proof gate：改动后未运行测试/构建则打回 Claude 重试
- 项目外私有 git 快照与 undo 恢复，含删除文件回收站
- Codex CLI 可选复核（只读、异步唤起、每请求至多两轮）
- 包名注册表校验、密钥写入拒绝与测试断言删除拦截

## 适用场景

- 不读代码的 vibe coding 场景核验 AI 改动是否真的跑通
- 误删或破坏文件后用 undo 恢复快照
- 拦截不可逆操作（删库、强推、删除分支/云端资源）
- 校验 AI 安装的依赖包名是否存在于公开注册表

## 场景标签

`代码审查` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L7:  A Claude Code plugin for people who build with AI but don't read code.
> L31: Claude Code, `python3`, and `git` are required. Codex is optional.

## 星数曲线

```mermaid
xychart-beta
    title "kks0488/vibe-claude 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-12-02 29 → 2026-12-31 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `191694dc1d53` · [字段定义](../../DATASET.md)*
