# zou172866/Antigravity-agy-cmd

⭐ 75 · JavaScript · 推送 2026-11-29 · [GitHub](https://github.com/zou172866/Antigravity-agy-cmd) · 个人维护 · 中文 README

**给 Google Antigravity 桌面/IDE 加护栏与自动路由的插件**

面向 Google Antigravity Desktop / IDE 的插件，为内置编码 agent 提供护栏机制：按任务规模路由（小改动直过、大改动先出计划）、Stop-hook 自动重试直到测试通过或达到上限、连续失败时切换只读根因诊断或派发 Boost 子代理、阻止绕过计划审批的硬护栏，以及免费账户配额保护与付费命令默认关闭。附带右侧 Sidecar 面板调整重试上限、测试门与账户档位，支持 SHA-256 校验的自更新，可通过终端 CLI 查询与配置。依赖 Google Antigravity Desktop、Node.js 20+ 与 Python 3.8+。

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

- 范围感知路由：小改动直过、3+ 文件改动先出计划等待批准
- Stop-hook 自动重试与可选交付测试门（支持单轮 skip tests 覆盖）
- 卡壳熔断：连续失败转入只读诊断，付费档可自动派发 Boost 子代理
- 右侧 Sidecar 面板实时调整配置，SHA-256 校验自更新与失败回滚

## 适用场景

- 测试未通过时阻止 agent 提前宣告完成并持续修复
- 免费账户避免误触付费命令与配额耗尽
- 多模块大改动强制先出计划并审批后再执行
- 通过面板调整重试上限、测试门与账户档位

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **Guardrail & auto-router plugin for Google Antigravity Desktop / IDE: never stop on failing tests · fresh-perspecti
> L20: **`agy-cmd` puts guardrails around Google Antigravity Desktop / IDE.** Install once and let it watch silently in th
> L32: Requires **Google Antigravity Desktop**, **Node.js 20+**, and **Python 3.8+**.

## 星数曲线

```mermaid
xychart-beta
    title "zou172866/Antigravity-agy-cmd 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 53 --> 77
    line [55, 66, 72, 74, 75]
```

2026-11-26 55 → 2026-11-30 75（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `b85e8869a5a4` · [字段定义](../../DATASET.md)*
