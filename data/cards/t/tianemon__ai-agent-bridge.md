# tianemon/ai-agent-bridge

⭐ 5 · JavaScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/tianemon/ai-agent-bridge) · [官网](https://www.npmjs.com/package/@tianemon/ai-agent-bridge) · 个人维护 · 中文 README

**读取其他 AI 编码工具会话的 CLI/MCP 桥接工具**

以只读方式解析本机多种 AI 编码工具（Codex、Claude Code、WorkBuddy、CodeBuddy、EasyMint、DeepSeek Harness）的会话文件，支持按轮次（如 last:5、around:40±2）读取结论、列表、标题与 grep 检索，支持项目作用域过滤。提供 CLI 与 stdio MCP server 两种形态，install 命令可向已适配客户端自动写入 MCP 配置并备份，未适配的 MCP 客户端可手写配置接入。零运行时依赖，Node ≥ 18（DeepSeek Harness 格式需 Node 内置 zstd，22.15+/23.8+）。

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

- 只读解析 6 种编码工具的本地会话文件，按轮次读取最终答复
- CLI（list/latest/read/grep）与 stdio MCP server（session_latest/session_read 等 5 工具）双形态
- install 自动写入已适配客户端的 MCP 配置并备份，支持 --dry-run 预览
- 零依赖，输出语言支持中英切换

## 适用场景

- A 工具额度用完后，让 B 工具读取 A 的最后结论并接着做
- 在 CLI 中查看和检索其他编码工具的历史会话
- 给任意 MCP 客户端挂载会话读取能力

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: 读取另一个 AI 编码工具的会话：**默认读取最新一轮的结论，可指定轮次**。
> L106: ## 作为 MCP server
> L158: 工具：`session_latest`、`session_list`、`session_read`、`session_grep`、`session_agents`。

## 星数曲线

```mermaid
xychart-beta
    title "tianemon/ai-agent-bridge 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-08"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-02 4 → 2026-12-08 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `b2b7cf237ce7` · [字段定义](../../DATASET.md)*
