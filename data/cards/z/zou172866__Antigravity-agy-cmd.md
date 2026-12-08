# zou172866/Antigravity-agy-cmd

⭐ 90 · JavaScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/zou172866/Antigravity-agy-cmd) · 个人维护 · 中文 README

**给 Google Antigravity 加护栏与自动路由的插件**

面向 Google Antigravity Desktop/IDE 用户的后台插件：按任务规模路由（小改动直通、大改动先出计划），Stop-hook 在测试失败时阻止提前停止并自动重试至通过或达到上限；免费账号在反复失败时派发只读排查子代理，付费账号可自动派发 Boost。含计划审批防绕过护栏、免费额度保护（付费命令默认关闭、主会话顺序执行）、右侧 Sidecar 面板实时调参与 SHA-256 校验自更新。安装需 Antigravity Desktop、Node.js 20+、Python 3.8+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Stop-hook 自动重试：测试失败时阻止提前停止直至通过或达到重试上限
- 按任务规模自动路由，多模块/批量任务匹配原生工作流
- 免费额度保护与卡壳熔断：连续失败切换只读根因诊断
- Sidecar 面板实时调整重试上限、测试门与账户档位

## 适用场景

- 免费账号避免误触付费 slash 命令并保护每周配额
- 让 agent 在测试不过时持续修复而不是提前宣告完成
- 只读计划模式下强制内联计划并等待人工审批
- 通过右侧面板随时调整重试与门控配置

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Guardrail & auto-router plugin for Google Antigravity Desktop / IDE: never stop on failing tests · fresh-perspecti
> L20: **`agy-cmd` puts guardrails around Google Antigravity Desktop / IDE.** Install once and let it watch silently in th

## 星数曲线

```mermaid
xychart-beta
    title "zou172866/Antigravity-agy-cmd 星数(近 11 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 52 --> 92
    line [55, 66, 72, 74, 75, 78, 82, 84, 86, 89, 89]
```

2026-11-26 55 → 2026-12-08 89（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `2bd7b9f61d11` · [字段定义](../../DATASET.md)*
