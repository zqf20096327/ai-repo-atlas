# JordanCoin/codemap

⭐ 729 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/JordanCoin/codemap) · 个人维护

**给编程 agent 提供代码架构上下文的 CLI/MCP 工具**

面向编程 agent 的命令行工具：解析各语言生态的真实导入规则，生成结构图、依赖图、改动影响范围（blast radius）与边界规则检查四类输出；每条依赖回答附带 complete/partial/unavailable 覆盖状态，区分「无依赖」与「无法判断」。通过 hooks、MCP（19 个工具，stdio）与 `codemap setup` 接入检测到的 agent（含 Codex）；提供 `codemap check` 规则检查并支持 CI 的 --diff 模式。macOS/Linux 经 brew、Windows 经 scoop 安装，静态二进制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务端提供 19 个工具，hooks 在会话开始/编辑前后自动注入上下文
- 依赖解析基于各生态真实规则（go.mod、package.json exports、tsconfig aliases），非字符串匹配
- 每条答案带覆盖状态（complete/partial/unavailable）并标明不可信来源
- check --diff 只报本分支新增违规，可接入已有技术债的 CI

## 适用场景

- 让编程 agent 在改代码前知道改哪个文件会破坏哪些依赖
- 用边界规则禁止 UI 层直接导入 DB 层并在 CI 检查
- agent 冷启动时快速获得仓库结构与最热文件清单

## 场景标签

 · 领域:开发者工具/AI 编程辅助

## 证据(README 行号)

> L3: > **codemap — structural ground truth for coding agents.**
> L112: - **MCP**: `codemap mcp` serves 19 tools over stdio. docs/MCP.md

## 星数曲线

```mermaid
xychart-beta
    title "JordanCoin/codemap 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 722 --> 730
    line [723, 725, 724, 725, 724, 725, 726, 727, 728, 729, 729]
```

2026-12-03 723 → 2027-01-01 729（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `0f7da6fe7bf1` · [字段定义](../../DATASET.md)*
