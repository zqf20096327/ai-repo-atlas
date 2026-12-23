# virsi/logisim-mcp

⭐ 24 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/virsi/logisim-mcp) · 个人维护 · 中文 README

**让 LLM 设计、编辑和验证 Logisim 数字电路的 MCP 服务器**

面向 Logisim Evolution 的 MCP 服务器，通过 stdio 与 agent 通信，使大语言模型无需打开 GUI 即可设计、编辑并以 .circ 原生格式验证数字电路。提供五组工具：文件 IO、底层元件构建、高级构建器（半加器、全加器、多路选择器等）、仿真与真值表验证、电路检查。要求 Python ≥ 3.10 与 Java ≥ 21，依赖 Logisim Evolution 5.0 fat-JAR。专为用 AI 助手做数字逻辑实验的学生构建。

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

- 约 40 个 MCP 工具，覆盖电路构建、真值表仿真与时序电路验证
- 高级构建器支持从真值表生成电路（build_from_truth_table）
- XML 解析拒绝 DOCTYPE/ENTITY，文件大小上限 25 MB，Java 子进程限时执行
- 一条 uvx setup 命令注册到 Cursor、Claude Desktop 或 Claude Code

## 适用场景

- 数字逻辑实验中让 AI 助手代为搭建和验证电路
- 通过真值表自动生成并检验组合/时序电路
- 批量为 .circ 工程运行测试向量与 DRC 检查

## 场景标签

 · 领域:教育/EDA 工具

## 证据(README 行号)

> L19: MCP (Model Context Protocol) server for Logisim Evolution 5.0.
> L22: students doing digital-logic labs with an AI assistant.
> L24: The server speaks stdio MCP. Tools fall into five groups:

## 星数曲线

```mermaid
xychart-beta
    title "virsi/logisim-mcp 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-27", "2026-12-09", "2026-12-10", "2026-12-23"]
    y-axis "stars" 18 --> 25
    line [19, 20, 22, 23, 24, 24]
```

2026-11-24 19 → 2026-12-23 24（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `887c0f8ea223` · [字段定义](../../DATASET.md)*
