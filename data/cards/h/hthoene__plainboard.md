# hthoene/plainboard

⭐ 177 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/hthoene/plainboard) · 个人维护

**自托管多智能体团队：经理规划、专员构建并落地你的软件**

自托管的多智能体软件开发平台：用户在聊天或看板中提出需求，manager agent 拆解工单并分配给各自有角色、模型与工具的专员 agent，agent 在隔离容器（shell/sudo/网络）中构建，完成分支合并成一次 check train，通过检查后自动落入主分支。支持多人协作（角色权限、@提及）、Ideas 看板、Flow 流水视图、一次点击决策、手机端界面；agent 可运行在订阅、API key 或自建模型服务器上，并作为 MCP server 供外部 AI 客户端访问。需要 Docker，一条命令启动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- manager 拆解工单、专员 agent 在独立容器中构建并测试
- 完成分支合并成 train 统一检查后自动落地主分支
- 多角色协作：同一 manager 聊天、@提及、订阅共享
- 支持 Claude/Codex 及自建模型服务器（Ollama、vLLM 等），并可作为 MCP server 接入外部客户端

## 适用场景

- 用自然语言描述需求让 agent 团队直接开发并合并代码
- 小团队多人共同向同一经理提交需求并跟踪看板进度
- 在自建模型服务器上运行 agent 以管理 token 成本

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: You say what you want. A manager agent plans the work, specialised agents build it,
> L145: - **A team per project.** Each agent has a role, a model, an effort level and its own tools. Claude
> L153: - **Runners on other servers.** A project's agents can work on a server of their own: it only needs

## 星数曲线

```mermaid
xychart-beta
    title "hthoene/plainboard 星数(近 16 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 135 --> 180
    line [138, 146, 160, 163, 164, 165, 166, 167, 168, 169, 170, 172, 174, 176, 177, 177]
```

2026-11-24 138 → 2026-12-23 177（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `0acfea01deee` · [字段定义](../../DATASET.md)*
