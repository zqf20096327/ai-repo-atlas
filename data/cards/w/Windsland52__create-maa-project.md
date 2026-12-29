# Windsland52/create-maa-project

⭐ 17 · TypeScript · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/Windsland52/create-maa-project) · 个人维护 · 中文 README

**为 MaaFW 开发者生成与维护 Pipeline/Agent 项目脚手架的 CLI**

面向 MaaFramework（MaaFW）应用开发者的脚手架命令行工具：交互式问答后生成可提交、可构建的 Pipeline 或 Python Agent 项目，并把选择记录到仓库内 maa-project.json，后续通过 --sync/--add/--update/--doctor 等显式命令做增量维护。内置写入前备份、失败回滚、运行锁与只读诊断；提供遵循 Agent Skills 规范的技能包，AI coding agent 读取指引后调用与人类相同的 CLI 命令。通过 npm 全局安装为主渠道，另有 PyPI 分发；不负责构建、打包与发布产物本身。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 交互式生成 Pipeline / Python Agent 两类项目，选择记录于 maa-project.json 可复现
- --sync/--add/--update 增量维护，含 OCR 模型拉取与 runtime 同步
- 写入前备份、失败自动回滚、项目运行锁与 --doctor 只读诊断
- 内置 Agent Skills 规范技能包，供 Claude Code、Codex 等 agent 接入

## 适用场景

- 快速初始化一个可直接提交构建的 MaaFW 项目
- 为已有项目补齐 dev-tools、github 自动化等 add-on
- 让 AI coding agent 按技能指引创建和维护 MaaFW 项目
- 同步 MaaFramework 与 GUI runtime 及 OCR 模型版本

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L11: `create-maa-project` 是 MaaFramework（MaaFW）应用项目的脚手架 CLI：回答几个问题，它会生成一个可以直接提交、构建的 Pipeline 或 Python Agent 项目。创建时的所有选择都
> L13: AI coding agent 推荐通过 Agent Skill 接入：agent 读取工作流指引后，直接调用与人类用户相同的 CLI 命令。
> L79: 这是 AI coding agent 的推荐接入方式。仓库内置遵循 Agent Skills 规范的技能包 `skills/create-maa-project`，为 Claude Code、Codex 等 AI 工具提供工作流指

## 星数曲线

```mermaid
xychart-beta
    title "Windsland52/create-maa-project 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-10", "2026-12-29"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-11-30 16 → 2026-12-29 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `9342aa8a9019` · [字段定义](../../DATASET.md)*
