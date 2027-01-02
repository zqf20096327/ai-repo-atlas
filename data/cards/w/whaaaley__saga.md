# whaaaley/saga

⭐ 3 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/whaaaley/saga) · [官网](https://github.com/whaaaley/saga#readme) · 个人维护

**让编码 agent 按计划逐步执行的 Rust CLI 与窗口工具**

Rust 编写的 CLI（saga）与图形窗口（saga-window），供使用编码 agent 的开发者约束 agent 的工作方式：用户将工作写成 saga 步骤文件，agent 一次只处理一个步骤，步骤通过命令检查、第二 agent 审查或用户 Accept 才放行。支持 stop hook 让 saga 唤醒 agent，审查发现按代码顺序回传给 agent，可接入 GitHub Actions 作为工作流步骤。提供 Linux x86_64 与 Apple Silicon 预编译二进制，Windows 经 WSL 运行 CLI，旧系统或 Intel Mac 需从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四类门机制：command_succeed、agent_review、agent_build、user_review
- 审查循环：每个发现引用代码行并按顺序回传给 agent
- saga window 显示所有项目的 saga 日志、步骤与问题列表
- 无服务器、无运行时、无账号、无遥测

## 适用场景

- 让编码 agent 按 TDD 步骤完成功能开发
- 在 CI 中以工作流步骤运行带检查门的 saga
- 防止 agent 自报完成但检查未实际通过

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L8: You build a saga: a list of steps, each with a check your agent must pass.
> L9: Your agent works on one step at a time, and moves on only when that step's check passes.
> L94: You need Rust with Cargo. From a clone's root, run `cargo install --path crates/saga` for the CLI, and `cargo insta

## 星数曲线

```mermaid
xychart-beta
    title "whaaaley/saga 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `35a62004fac4` · [字段定义](../../DATASET.md)*
