# MichengAI/dsh-pua

⭐ 83 · TypeScript · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/MichengAI/dsh-pua) · [官网](dsh-codex-desktop.micheng.dev) · 组织维护 · 中文 README

**为 DeepSeek Harness 注入 PUA 行为约束与验收循环的插件**

面向 DeepSeek Harness 的 TypeScript 插件，在 Agent 反复失败、过早放弃或草率宣告完成时注入纠偏提醒，要求换方法、查原因、核对证据；提供 15 种风味与角色模式、防作弊门（拦截读取隐藏基准答案）、按验收命令循环执行的 Loop 机制，以及 GFM 状态卡片与状态表。以 npm 包分发，通过 dsh plugin 命令安装，使用宿主已有模型配置，无需额外密钥；需 Node.js 22.19+ 与宿主 0.2.2+。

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

- 验收循环 Loop：填写验收命令与轮次上限，自动持续修正任务
- 防作弊门：拦截读取隐藏基准答案，变更测试/评分/CI 资产时注入提醒
- 15 种风味与 P7、P9、夸夸等角色模式，支持全局与单会话两级配置
- 界面配置面板与 /pua 命令族（on/off/again/done-check/evidence 等）

## 适用场景

- 让 Agent 修复测试时按 npm test 验收，最多循环 10 轮
- 防止 Agent 未验证就宣告任务完成
- 基准测试场景下拦截读取隐藏答案的作弊行为

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L18: > DSH PUA 将 原版 PUA 带到 DeepSeek Harness，在 Agent 反复失败、过早放弃或草率宣告完成时，引导它换方法、查原因、拿证据。社区维护，非 DeepSeek AI 或 PUA 官方产品。
> L66: 需要 Node.js 22.19 或更新版本。宿主支持范围：DeepSeek Harness `0.2.2+`（`>=0.2.2-rc.1 <0.3.0-0`），已在 `0.2.2-rc.1`、`0.2.2-rc.2`、`0.2.

## 星数曲线

```mermaid
xychart-beta
    title "MichengAI/dsh-pua 星数(近 13 点)"
    x-axis ["2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-21", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-03"]
    y-axis "stars" 34 --> 87
    line [50, 38, 66, 70, 71, 72, 73, 76, 77, 79, 80, 82, 83]
```

2026-10-31 50 → 2026-12-03 83（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `49b1695e6a9d` · [字段定义](../../DATASET.md)*
