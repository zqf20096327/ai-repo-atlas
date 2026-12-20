# ThinkIac/ThinkIac

⭐ 24 · JavaScript · 推送 2026-12-08 · [GitHub](https://github.com/ThinkIac/ThinkIac) · 个人维护

**给 agent 提供可组合包式工作环境的运行时基础设施**

以「基础设施即代码」方式组织的 agent 运行时：为 agent 组装由仓库、文件、终端、模型、工具、应用与自动化构成的工作环境，同一环境可被操作者检查、扩展与版本化。架构含 Launcher/Supervisor、Lógos 内核（包发现、依赖、授权、生命周期）、声明式包清单、事件总线（emit/pipeline/request）与 LogosType 类型化声明语言；调用前按策略执行授权。安装按 profile 组合 25 个包与 24 个应用，通过 npm 启动，数据存放于 geração 之外的独立状态目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 工作环境以包（manifest + 声明）为单位组织，可检查、扩展、版本化
- 事件总线提供 emit/pipeline/request 三种语义，调用契约内含授权策略
- LogosType 语言扩展 CoffeeScript，声明类型化资源并由编译器提取签名
- profile + lockfile 固定 geração，失败时可回滚到前一生成

## 适用场景

- 给 agent 搭配一个可追踪每步工具调用来源的工作环境
- 通过对话诊断、集成或实现包内工具并验证加载结果
- 按规格驱动（/spec）的工作流在独立 worktree 中实现变更

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Infraestrutura como código para desenvolver com agentes.** O ThinkIac dá ao agente um ambiente de trabalho compost
> L43: |Turno do agente|O Agent compõe contexto, consulta o catálogo, chama o modelo e aplica a política antes de executar
> L103: ThinkIac é uma distribuição do Lógos composta por perfis. A base contém o kernel,

## 星数曲线

```mermaid
xychart-beta
    title "ThinkIac/ThinkIac 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-26", "2026-11-29", "2026-12-13", "2026-12-20"]
    y-axis "stars" 16 --> 25
    line [17, 19, 20, 22, 24, 24]
```

2026-11-21 17 → 2026-12-20 24（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `3da7cd6e3bcf` · [字段定义](../../DATASET.md)*
