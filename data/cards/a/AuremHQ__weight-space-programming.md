# AuremHQ/weight-space-programming

⭐ 28 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/AuremHQ/weight-space-programming) · [官网](https://auremhq.github.io/weight-space-programming/) · 组织维护

**直接编辑小模型权重修复故障的开源工具包，eval gate 决定是否采纳**

wsp-kit 将 MIT CSAIL 的权重空间编程研究做成可运行的技能：定位权重文件、在自选测试提示上测基线、诊断失效方向，然后从指定层减去或衰减该方向（改动不超过 1% 权重）。改动须通过 eval gate——主指标至少提升 5 分且守卫指标回退不超过 2 分，否则拒绝发布。README 公布 7 次真实运行（Qwen3-0.6B、GPT2-124M、SmolLM2-1.7B，本地 CPU），2 次通过，并明确声明仅适用于小模型与单一可复现故障，不添加新能力，尚未证明普遍有效。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 三步流程：Detect→Diagnose→Fix，改动限制在 1% 以内权重
- eval gate 硬门槛：主指标 +5 且守卫回退 ≤2，未过门发布 0 权重
- 7 次真实运行全部公开，2 过 5 拒，含失败细节
- 提供 CLI、MCP server、wsp loop 后台监听与 serve-model 原地热更新/回滚

## 适用场景

- 自托管小模型出现可复现的循环/卡死故障，想不重训就修复
- 让 agent 通过 MCP 调用此工具包对模型做带门槛的权重修改
- 本地模型在后台持续监听新故障并自动迭代修复版本

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L16: > **wsp-kit by Aurem** — an engineering tool for small models. Try to fix small AI models by editing their weights 
> L114: - **kit/** — the runnable kit: engine, CLI, MCP server, task pack, and the universal real-model pipeline (`wsp run
> L135: For agents and harnesses, the same pipeline is an MCP server (requires `pip install 'wsp-kit[mcp]'` first):

## 星数曲线

```mermaid
xychart-beta
    title "AuremHQ/weight-space-programming 星数(近 10 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-26", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-20"]
    y-axis "stars" 17 --> 29
    line [18, 19, 21, 22, 23, 24, 26, 27, 28, 28]
```

2026-11-21 18 → 2026-12-20 28（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `487686bce8a6` · [字段定义](../../DATASET.md)*
