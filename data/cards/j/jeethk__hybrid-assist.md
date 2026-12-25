# jeethk/hybrid-assist

⭐ 3 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/jeethk/hybrid-assist) · [官网](https://github.com/jeethk/hybrid-assist) · 个人维护

**把大读取与长草稿委托给本地/免费模型的 Claude Code 插件**

以 Claude Code 插件（MCP server + 9 个工具/4 个技能）和独立终端命令两种形态运行：Claude 负责决策与复核，大体量工作（日志分析、长文摘要、测试草稿生成）委托给本地 Ollama 模型，失败检查后自动升级到 FreeLLMAPI 等免费托管层。内置逐项目数据策略（public/internal/restricted）控制数据是否外发、敏感信息先脱敏；提供 `hybrid-assist benchmark` 基于实测做模型路由。安装要求 Python 3.11+ 与 Ollama，无 pip 依赖。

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

- 本地模型失败检查后自动升级（escalate）到托管模型
- 逐项目数据策略文件控制外发，默认 internal 全本地
- benchmark 命令基于实测结果而非名称猜测做路由
- 安装器运行 138 项自测试并自动发现 Ollama（含 WSL 探测 Windows 宿主）

## 适用场景

- 让 Claude 只做复核，把 300 KB 日志排查交给本地模型以节省订阅用量
- 无 Claude 订阅时用终端命令在私有代码上完全离线运行
- 无 GPU 机器通过 FreeLLMAPI 免费托管层运行同一检查管线

## 场景标签

`模型网关` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9: Hybrid Assist is a plugin for Claude Code and a terminal tool. It hands self-contained jobs to cheaper models: readi
> L27: |**Hybrid Assist**|Checks the data policy, reads the files itself, shrinks big inputs, picks the best model, checks
> L39: > Can Claude Code itself run on free models, with no Claude at all? FreeLLMAPI can route Claude Code to free models

## 星数曲线

```mermaid
xychart-beta
    title "jeethk/hybrid-assist 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `7e09a2ed8eac` · [字段定义](../../DATASET.md)*
