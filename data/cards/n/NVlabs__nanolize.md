# NVlabs/nanolize

⭐ 716 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/NVlabs/nanolize) · [官网](https://nvlabs.github.io/nanolize/) · 组织维护 · 中文 README

**用编码 Agent 将仓库重写为 token 减半的 nano 版本**

由 NVIDIA Labs 发布的工具：调用用户已有的编码 Agent（Claude Code、Codex、Gemini 等）从零重写指定仓库，生成代码量/token 更少且通过冻结行为检查的 nano 版本。通过 uv/pipx 安装为运行时，以 Claude Code 插件或 MCP 服务器（nanolize serve）形式接入；运行在独立分支 nanolize-runs/ 中，不改动原 checkout；提供交互式本地页面选择保留的能力，支持 unattended 模式与 Slack 集群文档。附带 23 个示例重写仓库与技术报告。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 调用已有编码 Agent 执行重写，需 Python 3.11+、Git 与已登录 Agent
- 以 Claude Code 插件或 MCP 服务器（nanolize serve）接入
- 运行隔离在 nanolize-runs/ 独立分支，不动原 checkout
- 23 个示例仓库，1,318/1,318 冻结检查通过，token 平均降幅约 45-59%

## 适用场景

- 降低 Agent 读/改/运行代码库时的 token 开销
- 为大型开源库生成保留选定行为的精简版本
- 在 Agent 工作流中通过 MCP 接入仓库压缩能力

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L20: Agents write more of our code every day, and codebases bloat. Bloat is cognitive load. Agents pay for it in tokens,
> L46: 2. Add the plugin to your agent (or start the MCP server directly with `nanolize serve` in any other MCP client):

## 星数曲线

```mermaid
xychart-beta
    title "NVlabs/nanolize 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-10"]
    y-axis "stars" 182 --> 764
    line [230, 716]
```

2026-12-09 230 → 2026-12-10 716（+486）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `5fcdb6eb0028` · [字段定义](../../DATASET.md)*
