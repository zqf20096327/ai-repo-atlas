# IBM/aspera-cli

⭐ 105 · Ruby · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/IBM/aspera-cli) · [官网](https://ibm.github.io/aspera-cli/) · 组织维护

**给管理员/开发者/AI agent 提供 IBM Aspera 的命令行自动化接口**

以 Ruby gem 形式发布的开源 CLI 工具（ascli），用于自动化与操作 IBM Aspera 系列：通过多个插件对接 Aspera on Cloud、Faspex 5、Shares、HSTS、Node、Console、Orchestrator 与云对象存储，执行 FASP 高速传输、包管理、文件管理与运维工作流；支持 JSON/YAML/CSV 结构化输出与 JMESPath 过滤、按环境复用的 preset 配置及 vault 密钥管理；另可作为 MCP server 供 AI 客户端调用，AI 默认不可执行代码、不可自选写入位置且不接触密钥。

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

- 通过 aoc/faspex5/shares/node/server/console 等插件操作多种 IBM Aspera 产品
- 作为 MCP server（ascli mcp server）向任意 MCP 客户端暴露全部命令，支持本地 stdio 或 HTTPS+token/OAuth
- 提供 agent skill（skills/ascli）与 llms.txt，供编码 agent 自行发现命令与参数
- MCP 模式下 AI 不能执行代码、不能自选位置写文件、不接触密钥

## 适用场景

- 脚本化/定时执行高速文件传输与批处理任务
- 通过命令行管理 Aspera on Cloud、Faspex 等多产品的文件、包与权限
- 让 AI 助手或 agent 代替人工执行 Aspera 运维操作
- 分析 ascp 日志定位传输失败或速度慢的原因

## 场景标签

 · 领域:文件传输/自动化运维工具

## 证据(README 行号)

> L15: **`ascli`** is an open-source toolkit to automate, integrate and operate IBM Aspera products.
> L74: ## Use with AI assistants
> L26: - **Use AI**: let AI assistants and agents operate Aspera, in a shell or through the MCP server, without seeing sec

## 星数曲线

```mermaid
xychart-beta
    title "IBM/aspera-cli 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-02", "2026-12-23", "2026-12-24"]
    y-axis "stars" 101 --> 106
    line [102, 103, 105, 104, 105]
```

2026-11-25 102 → 2026-12-24 105（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `50e0caba2217` · [字段定义](../../DATASET.md)*
