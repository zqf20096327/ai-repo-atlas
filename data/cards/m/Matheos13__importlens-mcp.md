# Matheos13/importlens-mcp

⭐ 3 · Python · MIT · 推送 2026-11-27 · [GitHub](https://github.com/Matheos13/importlens-mcp) · [官网](https://pypi.org/project/importlens-mcp/) · 个人维护

**面向 Python 仓库的 MCP 服务器：只把相关文件喂给编码代理**

以 MCP 服务器形式为编码代理提供基于导入图的仓库上下文：用标准库 ast 解析 .py 文件，构建符号→定义文件、模块→导入方两张映射，通过 project_map、relevant_files、file_context、reindex 四个只读工具返回与某符号相关的定义文件、依赖接口与调用位置。无嵌入、无向量库、无网络与模型调用，默认索引当前目录，可设 IMPORTLENS_ROOT；提供 CLI 与 Python API，不解析动态导入。附 token 消耗基准与 24 次代理任务基准（样本量小，作者标注噪声范围）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 四个只读 MCP 工具：project_map / relevant_files / file_context / reindex
- 基于标准库 ast 构建导入图，无嵌入与向量库，毫秒级查询
- 工具声明 readOnlyHint 注解，不写盘、不出网、拒绝越界路径
- 提供独立 CLI（importlens-mcp map . 等）与 Python API

## 适用场景

- 让编码代理只读取与当前符号相关的文件以节省上下文
- 查询某符号的定义文件、调用位置与依赖接口
- 不用代理时直接在终端查看项目结构与符号相关性

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: importlens-mcp is a tiny MCP server that reads your Python project's *import graph* and hands your agent only the s
> L32: For any MCP client, point it at the `importlens-mcp` command (stdio transport). It indexes the current working dire

## 星数曲线

```mermaid
xychart-beta
    title "Matheos13/importlens-mcp 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-04"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-29 3 → 2026-12-04 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `16ea1fd1b679` · [字段定义](../../DATASET.md)*
