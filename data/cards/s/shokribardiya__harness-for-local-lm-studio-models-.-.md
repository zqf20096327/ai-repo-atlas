# shokribardiya/harness-for-local-lm-studio-models-.-

⭐ 5 · Python · BSL-1.0 · 推送 2026-11-30 · [GitHub](https://github.com/shokribardiya/harness-for-local-lm-studio-models-.-) · [官网](https://shokribardiya.github.io/Oblivions0.github.io/) · 个人维护

**为 LM Studio 本地模型提供受控工具运行时的安装器/CLI**

单文件 Python 安装器与控制 CLI（harness.py），生成并安装一个 LM Studio Tools Provider 插件（内嵌 TypeScript 模板，经 lms dev --install 注册），为 LM Studio 中运行的模型提供 32 个工具：工作区文件读写、Git 检查与 add/commit、任务跟踪、项目本地内存、Agent Skills 加载、以及对已加载辅助模型的一次性咨询。工具请求经 Zod 校验、预算限制、工作区边界与模型提示之外的确定性权限引擎授权；删除、命令执行、Git 写入默认禁用。自身不做沙箱、不加载/卸载模型、不支持 MCP 集成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSL-1.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 声明 32 个工具，覆盖工作区检查、受控编辑、Git、任务、内存与技能
- 模型提示之外的确定性授权层，支持按精确参数绑定的审批
- 安装器提供校验、备份、回滚、修复与自检
- 循环保护与串行执行：参数哈希去重、时间/输出限额、无 shell 调用

## 适用场景

- 在 LM Studio 中给本地模型接入受限的项目文件与 Git 工具
- 对模型工具调用做逐操作审批与审计
- 为模型提供项目级本地内存与技能加载

## 场景标签

`Agent 框架` `编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: ### A local-first agent tools runtime for LM Studio
> L10: Harness is a single-file installer and control CLI that generates an LM Studio Tools Provider plugin. It gives a mo
> L23: At runtime, the model decides whether to request a tool. Harness does not delegate authorization to the model. Ever

## 星数曲线

```mermaid
xychart-beta
    title "shokribardiya/harness-for-local-lm-studio-models-.- 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-11"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-05 5 → 2026-12-11 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `6b927e048f56` · [字段定义](../../DATASET.md)*
