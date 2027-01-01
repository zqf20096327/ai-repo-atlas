# Boarreto/repromend

⭐ 3 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Boarreto/repromend) · 个人维护

**自托管调试 agent：把运行时错误转成带测试的 PR**

面向 Python ASGI（FastAPI/Starlette）应用的自托管调试 agent：SDK 中间件捕获未处理异常，daemon 去重归档事件，按模块划分的 agent 在隔离 Docker 沙箱内以失败测试复现 bug，修复须通过回归测试、lint 与单元/契约测试后才以 GitHub PR 或本地草稿交付，不自动合并。模型经 LiteLLM 接入，也可用 manual 模式（无 API key）离线驱动。v1.0 覆盖 pytest 测试的 ASGI 应用；本地模型（Ollama）端到端路径尚未验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 按模块划分 agent，agent-scope.yaml 声明 owner_paths 与只读上下文
- RED/GREEN 流程：修复必须先在沙箱中通过回归测试与项目检查
- 经 LiteLLM 支持任意 provider，另有无需 API key 的 manual 模式
- 月度 token 预算统计与 80%/100% 阈值告警

## 适用场景

- 让线上的 FastAPI 应用异常自动转成可审查的修复 PR
- 在不给 agent 互联网访问的沙箱里验证补丁
- 用 manual 模式在无 LLM key 环境下体验修复流程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: ReproMend is a self-hosted debugging agent for Python ASGI applications. It captures unhandled exceptions, assigns 
> L19: You choose the model provider and define what each agent can read or change in `agent-scope.yaml`. Every fix is del

## 星数曲线

```mermaid
xychart-beta
    title "Boarreto/repromend 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `ba4049f28821` · [字段定义](../../DATASET.md)*
