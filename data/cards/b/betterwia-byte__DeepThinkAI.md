# betterwia-byte/DeepThinkAI

⭐ 4 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/betterwia-byte/DeepThinkAI) · 个人维护

**审计 Claude Code 声明与实际行为是否一致的插件**

以 Claude Code 插件形式运行：读取会话日志，对比 Claude 最终陈述与日志记录，标记声称执行但未执行的工具调用或文件读取；提供禁止词门控（命令执行前拦截违背用户禁令的操作，含 make/npm 等间接执行）、仓库探测（重复 id、不可能日期、无法失败的测试）与未读文件覆盖率报告。纯 Python 标准库实现，本地运行、无额外模型调用。当前消息输出为法语，仅识别英/法文声明，版本 0.7.0 标注为实验性。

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

- 审计器对比最终陈述与会话日志，检出未执行的工具与未读的文件
- 禁止词门控在命令执行前拦截违背用户禁令的操作（含间接执行形式）
- 纯 Python 标准库实现，本地运行且无额外模型调用
- 自带评估集、失败案例与成熟度文档

## 适用场景

- 核验 AI 助手是否真的运行了它声称执行的测试或工具
- 在 Claude Code 中禁止删除、联网等操作时获得执行前确认
- 克隆仓库后探测植入的缺陷与 README 中声称缺失的文件

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L8: **A Claude Code plugin that checks what Claude *says* it did against what it *actually* did.**
> L39: |**Auditor**|Compares Claude's final message with the session journal: tools claimed but never run, files claimed b
> L40: |**Gate**|Keeps your explicit prohibitions word for word ("don't run third-party code", "no network", "don't delete

## 星数曲线

```mermaid
xychart-beta
    title "betterwia-byte/DeepThinkAI 星数(近 3 点)"
    x-axis ["2026-12-20", "2026-12-22", "2026-12-25"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-20 3 → 2026-12-25 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b751273d9265` · [字段定义](../../DATASET.md)*
