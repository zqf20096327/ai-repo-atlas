# MaRi23333/dsh-subagent-library

⭐ 11 · TypeScript · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/MaRi23333/dsh-subagent-library) · 个人维护 · 中文 README

**DeepSeek Harness 的具名子代理名册插件：按名字派遣角色**

面向 DeepSeek Harness 桌面端与 Web 的插件，把常用子代理角色（名称、职责、提示词、模型与思考强度）保存为 YAML 名册（默认 ~/.dsh/subagents/），主会话通过 list_subagents 查询、delegate 按名字派遣，角色作为 DSH 原生子代理运行并回报。支持临时更换模型、多角色编队（_groups/）、profile 级模型路由。依赖宿主 0.2.2-rc.5 / 0.3.0-rc.2 的具名原生子代理能力，通过 npm 或 GitHub 以插件形式安装。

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

- 角色以 YAML 文件保存，支持提示词、模型路由与思考强度配置
- 主会话用 list_subagents / delegate 点名派遣，名册热生效
- 支持临时换模型与多角色编队分工
- 桌面端与 Web 可为同一角色分别配置模型

## 适用场景

- 把固定职责的角色（如审查、改写）点名派给主会话使用
- 为审核类任务组建编队，按分工逐位派遣
- 同一角色临时切换模型对比输出效果

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L13: 把常用的子代理保存在 DeepSeek Harness 的角色名册里。每个角色都有自己的名字、职责和提示词，可以指定模型与思考强度，也可以跟随主会话。配置一次，以后在桌面端或 Web 的对话里直接点名就能派活。
> L19: 主会话用 `list_subagents` 查看你保存的角色，用 `delegate` 把任务交给选中的那一位。角色会作为 DSH 的原生子代理启动，完成后向主会话汇报，你也可以继续追问。

## 星数曲线

```mermaid
xychart-beta
    title "MaRi23333/dsh-subagent-library 星数(近 3 点)"
    x-axis ["2026-12-20", "2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-20 10 → 2027-01-02 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `27a829b6c9c9` · [字段定义](../../DATASET.md)*
