# IBM/aspera-cli

⭐ 105 · Ruby · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/IBM/aspera-cli) · [官网](https://ibm.github.io/aspera-cli/) · 组织维护

**给管理员/开发者/AI agent 提供的 IBM Aspera 命令行自动化接口**

ascli 是 Ruby 编写的开源命令行工具，通过统一接口自动化操作 IBM Aspera 产品线：执行 FASP 高速传输（可选 ascp、Transfer Daemon、HTTP Gateway 等传输代理）、管理文件与软件包、调用各产品的 REST API 并支持 JSON/YAML/CSV/JMESPath 输出。按产品划分插件（aoc、faspex5、shares、node、console 等）。支持环境预设与密钥保险库配置。AI 集成方面提供 MCP server（ascli mcp server）与 Claude Code 插件形式的 agent skill，使 LLM 助手可在不接触密钥的前提下操作 Aspera。安装依赖 Ruby ≥ 3.3，另提供单可执行文件、便携包与容器镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 CLI 操作 Aspera on Cloud、Faspex、HSTS、Shares、Console 等多产品
- MCP server 与 agent skill 两种方式让 AI 助手执行 Aspera 命令
- MCP 模式下 AI 不可执行任意代码、不可自选路径写文件、不可见密钥
- 支持密钥保险库、可复用预设与 JMESPath 过滤的结构化输出

## 适用场景

- 用脚本或 CI/CD 批量自动化高速文件传输与运维流程
- 让编码 agent 通过 llms.txt 或插件自主操作 Aspera 传输
- 通过 MCP 客户端（Claude、VS Code）对话式管理 Aspera 产品
- 分析 ascp 日志定位传输失败或缓慢的原因

## 场景标签

 · 领域:文件传输/运维自动化

## 证据(README 行号)

> L15: **`ascli`** is an open-source toolkit to automate, integrate and operate IBM Aspera products.
> L26: - **Use AI**: let AI assistants and agents operate Aspera, in a shell or through the MCP server, without seeing sec
> L35: |MCP server, agent skill|AI assistants and AI agents|

## 星数曲线

```mermaid
xychart-beta
    title "IBM/aspera-cli 星数(近 4 点)"
    x-axis ["2026-11-16", "2026-11-26", "2026-12-02", "2026-12-04"]
    y-axis "stars" 101 --> 106
    line [102, 103, 105, 105]
```

2026-11-16 102 → 2026-12-04 105（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `a3c985292642` · [字段定义](../../DATASET.md)*
