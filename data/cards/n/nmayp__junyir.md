# nmayp/junyir

⭐ 8 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/nmayp/junyir) · [官网](https://nmayp.vercel.app/docs) · 个人维护

**为 Claude Code 用户降低 LLM 调用 token 成本的开源工具包**

Junyir 以 Claude Code 插件形式提供：裁剪新会话从不使用的工具与启动文本（每个新会话减少约 6000 tokens）、合并 subagent 调用、将独立问题批量发送并逐项校验重试。README 给出成对对照测试数据（Sonnet 5.6 列表价下 155 个项目节省 46.9%），并注明单一模型、精简配置节省有限、独立复现尚待完成等限制。提供只读检查命令（usage/startup/plan），另可接入 Codex 等其他 agent，MIT 许可。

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

- 裁剪新会话未使用的工具与启动文本，每个会话起始约减少 6000 tokens
- 独立问题批量单请求发送，逐项校验并单独重试失败项
- junyir usage/startup 只读命令统计 token 用量与未使用的 MCP 工具
- README 附带成对对照测试数据与可复现的校验脚本

## 适用场景

- 为 Claude Code 日常会话降低 token 成本
- 排查当前配置中未使用的 MCP 服务器与工具
- 本地运行随机对照实验比较插件设置

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: Junyir is a free, open-source toolkit that makes LLM calls cheaper while preserving quality, Claude Code first. Its 
> L5: Claude starts many subagents. For independent questions it can send a batch in one request, check each answer and re
> L71: For independent questions, Junyir can send a batch in

## 星数曲线

```mermaid
xychart-beta
    title "nmayp/junyir 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-30"]
    y-axis "stars" 7 --> 9
    line [8, 8]
```

2026-12-28 8 → 2026-12-30 8（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `befb292c7b8d` · [字段定义](../../DATASET.md)*
