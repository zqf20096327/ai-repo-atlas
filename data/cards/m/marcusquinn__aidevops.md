# marcusquinn/aidevops

⭐ 476 · Shell · MIT · 推送 2026-11-28 · [GitHub](https://github.com/marcusquinn/aidevops) · [官网](https://www.aidevops.sh) · 个人维护

**给开发者的 OpenCode AI DevOps 框架：从意图到验证交付**

aidevops.sh 是一个 OpenCode 插件与 AI DevOps 框架，将意图推进到已验证的交付结果。它组合 17 个主 agent、2,250+ 子 agent/skill/workflow、2,210+ 辅助脚本与 110+ 斜杠命令，提供按需加载的上下文、模型路由、Git 安全工作流、Pulse 定时调度与无人值守 worker、证据留存与会话交接。通过 brew/npm 安装，部署到 ~/.aidevops/ 并安装配置 OpenCode，支持 Claude Code 与 Codex CLI 作为交互运行时。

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

- 17 个主 agent、2,250+ 可寻址子 agent 与 111 个斜杠命令的分层结构
- Pulse 每 2 分钟调度无人值守 worker，处理标记 auto-dispatch 的 issue
- provider-neutral 的 simple/standard/thinking 工作负载路由分层
- 密钥管理、提示注入防御、操作验证与审计轨迹等安全机制

## 适用场景

- 用 AI agent 自主推进项目从需求到 PR 合并的全流程
- 为多个仓库配置定时例程与无人值守任务调度
- 在 OpenCode/Claude Code 运行时中统一管理团队 AI 开发工作流

## 场景标签

`编码 Agent` `工作流自动化` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **aidevops.sh** is an OpenCode
> L167: - **Recommended runtime:** OpenCode; Claude Code and Codex CLI are supported interactive runtimes
> L170: - **Routing:** provider-neutral `simple`, `standard`, and `thinking` workload tiers

## 星数曲线

```mermaid
xychart-beta
    title "marcusquinn/aidevops 星数(近 21 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 416 --> 481
    line [422, 423, 425, 434, 435, 421, 441, 445, 451, 452, 454, 455, 456, 467, 468, 469, 470, 471, 473, 474, 476]
```

2026-10-27 422 → 2026-11-29 476（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `713e16c5b812` · [字段定义](../../DATASET.md)*
