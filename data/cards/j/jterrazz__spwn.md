# jterrazz/spwn

⭐ 15 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/jterrazz/spwn) · [官网](https://spwn.sh) · 个人维护

**为 AI agent 配置专属机器的声明式管理工具（macOS）**

Spwn 将一个 Machinefile 声明转换为可工作的机器（本机 Mac 或其上的虚拟机）：声明镜像、CPU/内存/磁盘、插件等，工具对比文件与真实机器状态，仅生成缺失步骤；计划经 digest 校验，内容不符即中止 apply，不做静默变更。提供图形应用与终端命令两个入口共享同一引擎。当前版本 0.1.0，agents/specs/workflows 仍为草稿无命令，仅支持 Apple silicon 与 macOS 26+。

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

- Machinefile 声明机器状态，plan/apply 流程只执行缺失步骤
- digest 校验机制：计划与实际不符时 apply 在首步前停止
- 图形应用与终端命令共享同一引擎
- 安装器校验发布包校验和，支持双应用并行（Spwn Next）

## 适用场景

- 给 AI agent 准备一台可复现配置的专属机器
- 用文件记录并复现开发环境，避免手工配置漂移
- 先阅读变更计划再决定是否应用机器改动

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8: You want to give an AI agent a computer of its own. So you make a virtual machine,
> L37: - **A machine is this Mac, or a virtual machine on it.** Both can follow a file.
> L50: |Machines: create, plan, apply, check|Works, from the app and the terminal|

## 星数曲线

```mermaid
xychart-beta
    title "jterrazz/spwn 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-11-30 15 → 2026-12-29 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `9484d4faea00` · [字段定义](../../DATASET.md)*
