# MichengAI/dsh-pua

⭐ 96 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/MichengAI/dsh-pua) · [官网](dsh-codex-desktop.micheng.dev) · 组织维护 · 中文 README

**DeepSeek Harness 的 PUA 插件：推动 Agent 验证任务结果**

一个 TypeScript 编写的 DeepSeek Harness 插件，在 Agent 反复失败、过早放弃或未验证即宣告完成时注入提醒，引导其更换方法、核查原因并提交证据。提供 15 种风味与多种角色模式、按验收命令驱动的 Loop 循环（可设轮次上限）、防作弊门拦截读取隐藏基准答案，并通过 GFM 状态表与 KPI 卡在界面展示运行状态。以 npm 包分发，基于 tanweai/pua 3.5.1 适配，复用宿主的模型配置，需 Node.js 22.19+ 与宿主 0.2.2+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 验收 Loop：按验收命令自动让 Agent 修正，直到通过或达到轮次上限
- 防作弊门：拦截读取隐藏基准答案，变更测试/评分/CI 资产时注入提醒
- 15 种风味与 P7/P9/夸夸等角色模式，支持全局与会话级配置
- 状态卡与进度表使用宿主可渲染的 GFM 管道表

## 适用场景

- 让 Agent 修测试失败时自动循环修正直到 npm test 通过
- 防止 Agent 未验证就报告任务完成
- 给子代理与主会话统一施加任务推进提醒

## 场景标签

`提示工程` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L18: > DSH PUA 将 原版 PUA 带到 DeepSeek Harness，在 Agent 反复失败、过早放弃或草率宣告完成时，引导它换方法、查原因、拿证据。社区维护，非 DeepSeek AI 或 PUA 官方产品。
> L60: |PUA|引导 Agent 在失败时换方法、查原因，并在完成前验证结果|
> L66: 需要 Node.js 22.19 或更新版本。宿主支持范围：DeepSeek Harness `0.2.2+`（`>=0.2.2-rc.1 <0.5.0-0`），已在 `0.2.2-rc.1`、`0.2.2-rc.5`、`0.3.

## 星数曲线

```mermaid
xychart-beta
    title "MichengAI/dsh-pua 星数(近 11 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-31"]
    y-axis "stars" 79 --> 97
    line [80, 82, 83, 84, 86, 87, 90, 91, 93, 94, 96]
```

2026-12-01 80 → 2026-12-31 96（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `6944e3ff6650` · [字段定义](../../DATASET.md)*
