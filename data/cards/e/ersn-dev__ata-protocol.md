# ersn-dev/ata-protocol

⭐ 3 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/ersn-dev/ata-protocol) · 个人维护

**给编码 agent 的迁移做行为等价验证的 CLI 工具**

ATA 位于迁移工具与编码 agent 之间：记录旧程序基线输入，运行新旧两个程序并比较 stdout/stderr/退出码/文件改动，最终检查还会生成 agent 未见过的 sealed 输入并出具报告。agent 只能对差异提出契约修改（preserve/may-differ/must-change 等类别），由用户通过 ata decide 批准，agent 无法覆盖证据门槛。通过 ata-mcp（MCP 服务器）接入无 shell 的 agent。自身无 AI、不写代码，需 Rust 工具链从源码构建，状态为 experimental。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 记录基线输入并用 vary 标记自动生成变体输入做差分比较
- sealed 隐藏输入的最终检查与不可被 agent 覆盖的证据门槛
- 迁移契约提案机制：agent 提议、用户 ata decide 审批
- 提供 ata-mcp 服务器（7 个工具）供无 shell 的 agent 接入

## 适用场景

- 让编码 agent 把 Python 项目迁移到 Rust 后验证行为一致
- 无需配置直接比较两个命令行程序在相同输入下的输出差异
- 迁移中允许合理差异（如修复 bug）但需人工审批契约变更

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  Your coding agent writes the new program. ATA checks that it behaves like the old one.
> L18: ATA does that part. It runs the old and the new program itself, compares what they do, and shows the difference on 
> L223: ```json

## 星数曲线

```mermaid
xychart-beta
    title "ersn-dev/ata-protocol 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `64b936a9bb0f` · [字段定义](../../DATASET.md)*
