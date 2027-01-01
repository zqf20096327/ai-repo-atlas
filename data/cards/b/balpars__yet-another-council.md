# balpars/yet-another-council

⭐ 3 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/balpars/yet-another-council) · 个人维护

**复用已装 AI CLI 的多模型议事编排器：多模型辩论、评审与裁决**

YAC 是一个本地运行的 Python 应用：扫描 PATH 中已安装并登录的官方 AI CLI（claude/agy/zcode/codex/ollama），用 asyncio 并行编排多场议事，支持辩论、Karpathy 三阶段、MoA、盲评投票、红队五种算法，由 Judge 汇总输出裁决。提供 Web UI、Rich 终端界面、REST/OpenAI 兼容端点与 MCP 服务器。不需要 API key（外部 API 为可选项），每轮议事消耗订阅额度，需 Python 3.11+ 和至少一个支持的 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五种议事算法：辩论、Karpathy 议事会、MoA、盲评投票、红队压测
- 驱动已登录的官方 CLI（claude/agy/zcode/codex/ollama），无需 API key
- 提供 Web UI、REST API、OpenAI 兼容端点与 MCP 服务器
- 自动检测已装 CLI，模型列表每日自动刷新，可拖拽分配角色

## 适用场景

- 让多个已订阅的模型就一个架构方案辩论并给出裁决
- 对设计或论点做红队式压力测试
- 把议事会作为 OpenAI 兼容端点接入现有工作流
- 在编码代理（Claude Code/Cursor 等）中通过 MCP 调用议事会

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L13: > Put Claude, Gemini, GLM, Codex and local models in one room: they debate, review each other blindly or stress-tes
> L26: Many developers already have AI subscriptions that come with an official command-line tool. **YAC drives the offici

## 星数曲线

```mermaid
xychart-beta
    title "balpars/yet-another-council 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `3ddd96070a67` · [字段定义](../../DATASET.md)*
