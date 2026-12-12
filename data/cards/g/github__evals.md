# github/evals

⭐ 37 · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/github/evals) · [官网](https://aka.ms/evals) · 组织维护

**为 Copilot 定制技能/Agent/MCP 工具创建可复现评测的插件**

GitHub 官方的 Copilot 定制评测插件，覆盖六项技能：create（生成评测）、review（查看已保存结果）、improve（补充失败用例）、run（执行）、compare（对比两次运行）、setup（配置评测路径），通过 Copilot CLI /eval 命令、VS Code 扩展的 Evals Canvas 或自然语言调用。运行结果保存到项目内 .copilot/evals/results 以便变更后对比；提供可选的 13 工具 MCP server（默认不注册，仅支持 MCP 协议修订版 2026-07-28）。依赖 Node.js 24/22、@microsoft/vally-cli、Copilot CLI 与 Git，基于 Microsoft Vally 评测引擎。采用 GitHub Limited Use Source License 源码可用许可，预览阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 六项评测技能与 /eval 命令，支持自然语言跨 Plugin 主机调用
- 保存评测结果并支持变更后对比（/eval compare）
- 可选 13 工具 MCP server（copilot-evals），需客户端固定协议修订版 2026-07-28
- 运行前披露执行影响与 token/credit 成本的多轮审批机制

## 适用场景

- 为自己的 Copilot skill 或自定义 agent 建立可重复的评测
- 修改技能后对比新旧评测结果验证改动
- 通过 MCP 让其他应用调用评测工具

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Create, run and compare tests for your GitHub Copilot skills, custom agents and
> L11: |Six skills|`create`, `review`, `improve`, `run`, `compare` and `setup` (model-invocable in natural language across
> L129: |GitHub Copilot CLI|1.0.85|Native custom-agent and MCP execution|

## 星数曲线

```mermaid
xychart-beta
    title "github/evals 星数(近 15 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-12"]
    y-axis "stars" 1 --> 40
    line [4, 5, 11, 14, 16, 17, 18, 21, 25, 30, 33, 35, 36, 37, 37]
```

2026-11-13 4 → 2026-12-12 37（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `01a6cffa8a3f` · [字段定义](../../DATASET.md)*
