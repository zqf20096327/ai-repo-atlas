# zou172866/Antigravity-agy-cmd

⭐ 89 · JavaScript · 推送 2026-12-06 · [GitHub](https://github.com/zou172866/Antigravity-agy-cmd) · 个人维护 · 中文 README

**Google Antigravity 的守护与自动路由插件：按任务分发智能体**

面向 Google Antigravity Desktop/IDE 的插件，在后台为编码智能体加护栏：按改动规模路由到直答、计划或原生多智能体工作流；Stop-hook 在测试/构建失败时阻止提前退出并自动重试至通过或达上限；重复失败时切换到只读排查（免费账号派只读调查者，Pro/Ultra 可自动派 Boost 子智能体）；强制内联计划阻止绕过审批，默认关闭付费专属命令以保护免费额度；右侧面板可实时调整重试上限、测试门控等，并支持 SHA-256 校验的自动更新。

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

- 范围感知路由：小改动直答，大改动先出计划待批
- Stop-hook 自动重试：测试失败不停止，直到通过或达上限
- 卡壳熔断：连续失败转只读根因诊断，付费档自动派 Boost 子智能体
- Sidecar 面板实时调参，SHA-256 校验自更新并支持失败回滚

## 适用场景

- 让编码智能体改代码后自动修到测试通过为止
- 免费账号避免误触付费命令并节省每周配额
- 多文件批量改动按工作流自动分发给子智能体
- 防止只读计划模式下智能体绕过审批直接改码

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Guardrail & auto-router plugin for Google Antigravity Desktop / IDE: never stop on failing tests · fresh-perspecti
> L20: **`agy-cmd` puts guardrails around Google Antigravity Desktop / IDE.** Install once and let it watch silently in th
> L114: Hooks and installers are verified locally; live free-tier reviewer dispatch in the App and IDE remains to be verif

## 星数曲线

```mermaid
xychart-beta
    title "zou172866/Antigravity-agy-cmd 星数(近 10 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 52 --> 92
    line [55, 66, 72, 74, 75, 78, 82, 84, 86, 89]
```

2026-11-26 55 → 2026-12-07 89（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `47ccd4320ce2` · [字段定义](../../DATASET.md)*
