# HMAKT99/AKF

⭐ 25 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/HMAKT99/AKF) · [官网](https://akf.dev) · 个人维护

**给 AI 生成文件附加信任元数据的文件格式与核查工具**

AKF 是一个为 AI 生成文件携带信任元数据的文件格式：以 stamp/check 工作流记录置信分、验证证据与来源链，支持 falsifiable replay（可重跑探针验证声明）、EU AI Act 合规审计命令，以及 receipts 功能记录 coding agent 实际运行的测试退出码。提供 Python/TypeScript 双 SDK、CLI、MCP server（11 个工具）、agent skill 与 Claude Code 插件，可嵌入 docx/pdf/html/png 等 10+ 种格式。面向使用 coding agent 的开发者与合规场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- stamp/check 工作流：验证状态随文件传递，供下一个 agent 或人类读取
- replay 探针：声明附可重跑检查，失败输出 REFUTED/UNREPLAYABLE
- receipts hook 记录每次测试/lint/build 的真实退出码，拦截「失败报成功」
- 支持 MCP server、agent skill、shell hook 与 10+ 种文件格式的原生嵌入

## 适用场景

- 让 coding agent 在多会话/多工具间共享已验证状态，避免重复跑测试
- 审计 AI 生成文件的来源链与置信分，输出 EU AI Act 合规报告
- 记录并核对 agent 声称的结果与实际运行退出码的差异

## 场景标签

 · 领域:AI 治理/开发工具链

## 证据(README 行号)

> L9:  AKF — The AI Native File Format
> L11:  One <code>akf check</code> line (~20 tokens, ~0.1&nbsp;s) tells the next agent whether to re-verify.
> L139: AKF is designed **agent-first**. One-line APIs for checking, stamping, streaming, and auditing.
> L171: AKF ships an MCP server so any AI agent can create, validate, scan, and audit trust metadata.

## 星数曲线

```mermaid
xychart-beta
    title "HMAKT99/AKF 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-28", "2026-12-02", "2026-12-07", "2026-12-21"]
    y-axis "stars" 21 --> 26
    line [22, 23, 24, 25, 25]
```

2026-11-22 22 → 2026-12-21 25（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e23a71c45363` · [字段定义](../../DATASET.md)*
