# aqiu817/dsh-llm-agentrouter

⭐ 40 · JavaScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/aqiu817/dsh-llm-agentrouter) · 个人维护 · 中文 README

**把 AgentRouter 中转站接入 DeepSeek Harness 的路由插件**

以 DeepSeek Harness（DSH）插件/bundle 形式发布：在 cordis.patch.yml 声明一条 pi-ai 路由指向 AgentRouter 中转站，出站时把哨兵主机改写为国内/国际端点、替换 User-Agent、按端点绕过进程代理直连，并为工具 schema 补齐 required 数组。提供设置页端点开关、静默重试（重发中转站渠道方言拒绝的 400/5xx）与桌面端路由自愈。依赖宿主进程与 Node 22，支持 GPT/DeepSeek 类模型的 /v1/responses 协议。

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

- 单条路由 + 设置页在国内/国际端点间切换，模型选择器不重复
- 静默重试重发中转站渠道方言拒绝（5xx/特定 400），默认关闭
- 桌面端 profile 补丁覆盖路由时在配置解析期自动合并回去
- 69 项行为测试覆盖改写、直连、重试与路由自愈

## 适用场景

- 在 DeepSeek Harness 中经 AgentRouter 中转站调用 GPT/DeepSeek 模型
- 国内/国际网络环境下切换中转站端点并处理代理直连差异
- 桌面端 profile 被覆盖后恢复中转站路由

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6: 把 AgentRouter 中转站接入 DeepSeek Harness 的 profile bundle：一条 provider 路由、当前模型及其推理档位，一个在「设置 → 插件」里切换国内 / 国际端点的开关，以及一层让出站请
> L22: |路由声明|`cordis.patch.yml`|覆盖 `llm-pi-ai` 行，声明单条 `agentrouter` 路由，`baseURL` 指向一个哨兵主机|
> L34: 本插件使用兼容方式支持了 AgentRouter 中转站请求。

## 星数曲线

```mermaid
xychart-beta
    title "aqiu817/dsh-llm-agentrouter 星数(近 9 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-16", "2026-11-21", "2026-11-28", "2026-12-02", "2026-12-06"]
    y-axis "stars" 34 --> 41
    line [35, 36, 37, 38, 37, 38, 39, 40, 40]
```

2026-11-06 35 → 2026-12-06 40（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `d656ad544eb2` · [字段定义](../../DATASET.md)*
