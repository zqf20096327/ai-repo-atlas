# HMAKT99/AKF

⭐ 26 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/HMAKT99/AKF) · [官网](https://akf.dev) · 个人维护

**为编码 agent 生成审计回执的工具：核对声称与实际执行**

AKF 是一个 AI 原生文件格式及配套 CLI，用于记录和审计编码 agent 的工作：`akf receipts` 读取本机各编码 agent 留下的日志，比对 agent 声称的测试结果与实际运行的退出码，识别隐藏失败（打印失败但退出码为 0）；`--install` 以 hook 方式把每次测试/构建运行写入本地 jsonl 回执。还提供文件信任戳（stamp/check）、可重放探针、MCP server（11 个工具）与 agent skill。回执为本地未签名文件，具 shell 权限的 agent 仍可伪造，作者建议在 CI 重跑确认。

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

- 读取 25 种编码 agent 的本地日志生成审计回执（receipts）
- 检测隐藏退出码与打印失败但报成功的运行
- 文件信任戳机制：stamp/check/replay，携带信任分与证据
- 提供 MCP server（11 个工具）与 agent skill 集成

## 适用场景

- 审计编码 agent 是否谎报测试通过
- 在文件上记录验证证据供后续 agent 或团队查证
- 按 EU AI Act 等法规对文件做合规审计

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L40: What did your coding agent *claim*, and what did it *actually run*? One command, no setup, nothing sent anywhere:
> L51: **Works with the coding agents you already use.** It reads the history each one keeps on your machine: Claude Code,
> L92: Receipts are written by the hook from the harness record, not from what the model says. They are AKF units, so any 
> L179: AKF is designed **agent-first**. One-line APIs for checking, stamping, streaming, and auditing.

## 星数曲线

```mermaid
xychart-beta
    title "HMAKT99/AKF 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-07", "2026-12-24", "2026-12-29"]
    y-axis "stars" 22 --> 27
    line [23, 24, 25, 26, 26]
```

2026-11-30 23 → 2026-12-29 26（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `3d2def97a2c5` · [字段定义](../../DATASET.md)*
