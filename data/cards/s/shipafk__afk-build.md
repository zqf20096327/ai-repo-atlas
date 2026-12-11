# shipafk/afk-build

⭐ 3 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/shipafk/afk-build) · 个人维护

**无人值守编码插件：从规格到测试、评审、提交**

Claude Code 插件，提供规格访谈、里程碑计划审批与无人值守运行器：每步以全新 claude -p 会话写失败测试、实现并通过独立只读评审，运行器按门命令执行校验、限定允许路径、扫描密钥后逐切片提交到 autorun 分支，从不推送；遇到开放问题写入 INBOX 等待用户作答。支持任意语言（门命令自定），等待用量限额重置，支持 STOP 文件与桌面通知。已在 macOS 验证，不支持 Windows/WSL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每步全新 claude -p 会话，spec 摘要与已记录决策随切片传递
- 运行器而非模型做校验：门命令退出码、允许路径、密钥扫描、评审 PASS 后才提交
- 两次修复失败即 stash 并跳过；开放问题写入 INBOX 暂停切片
- 等待用量限额重置、支持 STOP 文件与桌面通知，永不推送

## 适用场景

- 睡前把想法交给它，早晨收获逐切片提交的代码与报告
- 为功能里程碑生成带验收标准的 SPEC 并分切片实现
- 在不暴露生产凭据的容器里整夜自动化开发

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L6:  A Claude Code plugin: a spec interview, one approved plan per milestone, and an unattended runner that builds slice
> L17: You answer a short interview and approve each plan. Fresh Claude Code sessions then write failing tests, make them
> L53: - **The runner decides, not the model.** It runs your gate commands, rejects changes outside the slice's allowed pa

## 星数曲线

```mermaid
xychart-beta
    title "shipafk/afk-build 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `bc2dcd215ad9` · [字段定义](../../DATASET.md)*
