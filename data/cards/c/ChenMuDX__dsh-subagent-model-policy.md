# ChenMuDX/dsh-subagent-model-policy

⭐ 3 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/ChenMuDX/dsh-subagent-model-policy) · 个人维护 · 中文 README

**DSH 插件：管理子智能体模型选择策略与模型池**

面向 DeepSeek Harness 宿主的插件，管理子智能体的模型选择策略、候选模型池与执行证据。工作区内维护共享策略库，会话与项目各选一条策略，0.6.0 新增跨工作区全局兜底层；解析顺序为插件开关→会话→项目→全局→宿主，指针不回写。提供策略/模型池/执行洞察三类会话面板与全局面板，暴露 subagent_policy 与 delegate_with_policy 两个 Agent 工具；不修改宿主授权、主模型或原生工具参数，默认关闭。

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

- 会话/项目/全局/宿主四层策略解析顺序，指针不回写
- 工作区共享模型池与能力卡，模型池为工作区层唯一候选来源
- 执行洞察以 assistant/message 为实际响应证据，区分拟请求路由
- delegate_with_policy 工具要求自选模式显式填写精确 provider/model

## 适用场景

- 为子智能体委派配置固定模型或按能力卡路由选型
- 团队在同一工作区共享策略库与模型池
- 核验子智能体实际响应模型与策略是否一致

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: 作者：lez · DeepSeek Harness `^0.2.2-rc.1 || ^0.3.0-rc.1`（`0.2.2-rc.1` ～ `0.2.3-alpha.4` 实机验证；支持 `0.3.0-rc.1` 与 `0.3.0-
> L15: 管理子智能体的模型选择策略、候选模型池与执行证据：工作区内一份共享策略库，会话与项目各选一条，工作区层以模型池为唯一候选来源；0.6.0 新增的全局层跨工作区兜底，自带策略内容并直接引用宿主放行的模型（「模型池是唯一来源」的明确例
> L149: - `subagent_policy`：读取策略、模型说明、注入预览与运行回读。

## 星数曲线

```mermaid
xychart-beta
    title "ChenMuDX/dsh-subagent-model-policy 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-19 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `90ea6bde1a2b` · [字段定义](../../DATASET.md)*
