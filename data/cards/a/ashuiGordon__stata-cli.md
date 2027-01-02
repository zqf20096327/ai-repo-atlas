# ashuiGordon/stata-cli

⭐ 61 · Python · 推送 2026-12-29 · [GitHub](https://github.com/ashuiGordon/stata-cli) · [官网](https://ashuigordon.github.io/stata-cli/) · 个人维护 · 中文 README

**给 AI 编码助手调用本机 Stata 的命令行工具**

基于 PyStata 的 Stata 命令行工具，供终端用户及 Codex、Claude Code、Cursor 等 agent 通过 Bash 调用本机 Stata。提供常驻 daemon 会话、JSON Lines 流式多请求执行、.do 文件运行、数据/变量/矩阵/宏的 JSON 读取、图表导出与执行中断。安装时向检测到的 agent 客户端自动注册 SKILL.md 技能文件，并提供 61 主题的 Stata 参考技能库。MIT 许可，但 Stata 本体需用户自备独立许可（17+ 版本）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- JSON Lines 流式执行与常驻 daemon，支持 --session 并行会话
- r()/e()/s() 结果、矩阵、变量元数据以结构化 JSON 返回
- 向检测到的 Codex/Claude Code 安装自动注册技能（skill install/uninstall）
- 内置 61 主题 Stata 参考技能库，含计量经济学与因果推断

## 适用场景

- 让 Claude Code/Codex/Cursor 直接运行 .do 文件并读取回归结果
- 在同一个常驻会话里连续发送多条 Stata 请求而无需重复加载数据
- 在终端查看数据集、导出图表、中断长时间运行的命令

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: stata-cli: agent-native Stata CLI for AI coding agents
> L13: ashuiGordon/stata-cli runs Stata locally through PyStata. Run a do-file, inspect a dataset, or export a graph from 
> L29: - **Open source** — The CLI uses the MIT license. Stata requires a separate license.

## 星数曲线

```mermaid
xychart-beta
    title "ashuiGordon/stata-cli 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-16", "2026-12-31", "2027-01-02"]
    y-axis "stars" 59 --> 62
    line [61, 60, 61, 61]
```

2026-12-03 61 → 2027-01-02 61（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `d87029a8885d` · [字段定义](../../DATASET.md)*
