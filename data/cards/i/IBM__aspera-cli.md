# IBM/aspera-cli

⭐ 105 · Ruby · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/IBM/aspera-cli) · [官网](https://ibm.github.io/aspera-cli/) · 组织维护

**给管理员、开发者和 AI agent 的 IBM Aspera 命令行自动化工具**

Ruby 编写的开源 CLI 工具包，用于自动化和管理 IBM Aspera 产品线：运行 FASP 高速传输、管理 Aspera on Cloud/Faspex 5/Shares/HSTS/Console/Orchestrator 的文件、软件包与管理工作流。每个产品对应一个插件，REST API 调用以命令形式提供，支持 JSON/YAML/CSV 输出与 JMESPath 过滤，预设与密钥存于 vault。AI 集成方式：shell 中的 agent skill（含 Claude Code 插件）与 MCP server，MCP 模式下 AI 不能执行代码、写任意文件且不可见密钥。安装需 Ruby ≥ 3.3，另有单文件可执行程序与容器镜像。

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

- MCP server 暴露全部命令，支持本地 stdio 或 HTTPS+token/OAuth
- agent skill 与 llms.txt 供编码类 agent 自行发现命令与参数
- 传输代理可选：ascp、Transfer Daemon、HTTP Gateway、Node API
- OpenSSF Best Practices 银牌、测试覆盖率高、密钥不进命令行与 AI 客户端

## 适用场景

- 脚本、调度器或 CI/CD 中批量执行高速文件传输
- 用一条命令行界面管理 Aspera on Cloud、Faspex 5 等多个产品
- 让 AI 助手代为操作 Aspera 文件传输与包管理
- 分析 ascp 日志定位传输失败或变慢的原因

## 场景标签

 · 领域:文件传输/运维自动化

## 证据(README 行号)

> L15: **`ascli`** is an open-source toolkit to automate, integrate and operate IBM Aspera products.
> L26: - **Use AI**: let AI assistants and agents operate Aspera, in a shell or through the MCP server, without seeing sec
> L84: `ascli` lets AI assistants and AI agents (LLM) operate IBM Aspera products for you, with the same commands, presets

## 星数曲线

```mermaid
xychart-beta
    title "IBM/aspera-cli 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-23", "2026-12-24", "2026-12-30"]
    y-axis "stars" 102 --> 106
    line [103, 105, 104, 105, 105]
```

2026-12-01 103 → 2026-12-30 105（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `919b8b63a72a` · [字段定义](../../DATASET.md)*
