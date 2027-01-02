# HMAKT99/AKF

⭐ 26 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/HMAKT99/AKF) · [官网](https://akf.dev) · 个人维护

**给编码 agent 的产出盖信任戳、审计其真实执行记录的文件格式与 CLI**

AKF 定义一种携带信任元数据的文件格式（自称 AI native format），核心由两部分组成：`akf receipts` 读取本机各编码 agent 留下的会话日志，对比 agent 声称的结果与实际命令退出码，找出隐藏失败与报成功却退出 0 的运行；`akf stamp/check` 机制让文件携带验证证据、来源链与信任分，并支持可复跑的 falsifiable probe recipe。通过 pip/npm 分发，提供 Python/TypeScript API、CLI、MCP server（11 个工具）与 agent skill，全程本地运行不上传。限制：receipts 为本地未签名文件，持有 shell 权限的 agent 仍可篡改；部分 agent 的历史格式不支持读取。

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

- akf receipts 审计 25 种编码 agent 的日志，识别隐藏退出码与假成功
- akf stamp/check 为文件附加信任分、验证证据与来源链
- 可复跑的 probe recipe：探测失败标记 REFUTED
- 提供 MCP server（11 个工具）与面向 18+ agent 的 skill 安装方式

## 适用场景

- 审计编码 agent 是否真的跑通了测试还是谎报成功
- 让 agent 之间传递已验证文件时不必重复验证
- 按 EU AI Act 等法规生成文件级合规审计
- 区分文件由 AI 还是人工产出并追踪来源链

## 场景标签

 · 领域:AI 治理/开发工具

## 证据(README 行号)

> L7:  AKF — The AI Native File Format
> L42: What did your coding agent *claim*, and what did it *actually run*? One command, no setup, nothing sent anywhere:
> L189: AKF is designed **agent-first**. One-line APIs for checking, stamping, streaming, and auditing.

## 星数曲线

```mermaid
xychart-beta
    title "HMAKT99/AKF 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-24", "2027-01-02"]
    y-axis "stars" 23 --> 27
    line [24, 25, 26, 26]
```

2026-12-04 24 → 2027-01-02 26（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `4edee1452f04` · [字段定义](../../DATASET.md)*
