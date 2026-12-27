# MichengAI/dsh-pua

⭐ 94 · TypeScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/MichengAI/dsh-pua) · [官网](dsh-codex-desktop.micheng.dev) · 组织维护 · 中文 README

**DeepSeek Harness 的 PUA 插件：督促 Agent 换方法并验证完成**

面向 DeepSeek Harness 的社区维护插件（npm 包 @michengai/dsh-pua），在 Agent 反复失败、过早放弃或草率宣告完成时注入提醒，引导其换方法、查原因并核对证据。机制包括 15 种风味与角色模式、按验收结果继续的 Loop（验收命令+轮次上限）、防作弊门（拦截读取隐藏基准答案）、GFM 管道表状态卡，以及全局/会话两级配置。宿主要求 Node.js 22.19+ 与 DeepSeek Harness 0.2.2+，复用宿主已有模型配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 失败时提醒 Agent 换方法，完成前要求核对证据
- 验收 Loop：填写验收命令与轮次上限，持续修正直到通过或取消
- 防作弊门拦截读取隐藏基准答案，变更测试/评分/CI 资产时注入提醒
- 15 种大厂风味与多种角色模式，界面可配置

## 适用场景

- 让 Agent 修复测试失败并用 npm test 循环验收直到通过
- 防止 Agent 未验证就宣称任务完成
- 在 DSH 界面按会话调整提醒风格与开关

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L18: > DSH PUA 将 原版 PUA 带到 DeepSeek Harness，在 Agent 反复失败、过早放弃或草率宣告完成时，引导它换方法、查原因、拿证据。社区维护，非 DeepSeek AI 或 PUA 官方产品。
> L60: |PUA|引导 Agent 在失败时换方法、查原因，并在完成前验证结果|
> L66: 需要 Node.js 22.19 或更新版本。宿主支持范围：DeepSeek Harness `0.2.2+`（`>=0.2.2-rc.1 <0.5.0-0`），已在 `0.2.2-rc.1`、`0.2.2-rc.5`、`0.3.

## 星数曲线

```mermaid
xychart-beta
    title "MichengAI/dsh-pua 星数(近 11 点)"
    x-axis ["2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-27"]
    y-axis "stars" 79 --> 95
    line [80, 82, 83, 84, 86, 87, 90, 91, 93, 94, 94]
```

2026-11-28 80 → 2026-12-27 94（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `cd047949fc68` · [字段定义](../../DATASET.md)*
