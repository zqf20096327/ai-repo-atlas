# MichengAI/dsh-pua

⭐ 96 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/MichengAI/dsh-pua) · [官网](dsh-codex-desktop.micheng.dev) · 组织维护 · 中文 README

**DeepSeek Harness 插件：引导 Agent 换方法验证结果**

面向 DeepSeek Harness 的社区维护插件，将上游 tanweai/pua 3.5.1 适配到 DSH：在 Agent 反复失败或草率宣告完成时注入提醒，引导重新检查思路、核对证据；提供 15 种风味与角色模式、按验收结果继续的 Loop 机制、拦截读取隐藏基准答案的防作弊门，以及全局与会话级配置界面。需 Node.js 22.19+ 与宿主 0.2.2+，通过 dsh plugin 命令安装，复用宿主已有模型配置。README 声明实际效果取决于所用模型和任务。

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

- 验收 Loop：按验收命令与轮次上限驱动 Agent 持续修正
- 15 种大厂风味与 P7/P9/夸克妈妈等角色模式
- 防作弊门拦截读取隐藏基准答案并在变更测试/评分资产时注入提醒
- 支持 8 种语言的界面与配置

## 适用场景

- 让 Agent 修复测试失败并循环验证直到通过
- 在 Agent 提前宣告完成时要求其提供交付证据
- 限制 Agent 读取隐藏基准答案避免评测作弊

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L18: > DSH PUA 将 原版 PUA 带到 DeepSeek Harness，在 Agent 反复失败、过早放弃或草率宣告完成时，引导它换方法、查原因、拿证据。社区维护，非 DeepSeek AI 或 PUA 官方产品。
> L64: ## 安装
> L66: 需要 Node.js 22.19 或更新版本。宿主支持范围：DeepSeek Harness `0.2.2+`（`>=0.2.2-rc.1 <0.5.0-0`），已在 `0.2.2-rc.1`、`0.2.2-rc.5`、`0.3.

## 星数曲线

```mermaid
xychart-beta
    title "MichengAI/dsh-pua 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-31", "2027-01-01"]
    y-axis "stars" 81 --> 97
    line [82, 83, 84, 86, 87, 90, 91, 93, 94, 96, 96]
```

2026-12-02 82 → 2027-01-01 96（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `b63cb2df2ae9` · [字段定义](../../DATASET.md)*
