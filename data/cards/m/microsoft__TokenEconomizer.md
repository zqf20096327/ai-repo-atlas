# microsoft/TokenEconomizer

⭐ 9,385 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/microsoft/TokenEconomizer) · 组织维护

**为编码 Agent 会话做黑盒成本控制的插件**

以插件形式为 Claude Code、Codex、GitHub Copilot CLI、Pi 等 Agent 提供成本控制，不修改 Agent 本身。通过三种机制削减重复开销：micro-skills 从跨会话重复失败与周期性模型审查中沉淀仓库事实并在会话开始注入；tool pruning 经多个会话未使用后从 Agent 自身设置中移除工具；failure-loop intervention 用 judge 模型判断卡死并注入改道提示，不代用户终止回合。模型调用复用用户已有登录，学习内容存于本地 ~/.tokeneconomizer，各机制可单独开关。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- micro-skills：从重复失败与每 k 会话的模型审查中学习仓库事实，被后续会话矛盾即丢弃
- tool pruning：按未使用次数与会话数阈值移除工具定义，可一键恢复
- failure-loop intervention：judge 模型以阈值判定卡死并注入改道提示，最多 r 次
- 以缓存计价统计成本并计入插件自身模型调用，数据留在本机

## 适用场景

- 在同一仓库反复使用编码 Agent 时降低重复 token 开销
- 防止 Agent 会话陷入重复失败的循环
- 减少每个请求携带的未使用工具定义

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L57: TokenEconomizer is a plugin for **Claude Code**, **Codex**, the **GitHub Copilot CLI** and **Pi**,
> L88: rediscovered, the same unused tools sent, the same kinds of failing loops. TokenEconomizer leaves
> L89: the agent's model, weights and code alone and learns across a repository's sessions instead of

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/TokenEconomizer 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 7306 --> 9486
    line [7487, 7656, 7771, 7842, 7903, 7955, 8030, 8113, 8145, 8167, 8204, 8243, 8281, 8324, 8338, 8369, 8396, 8430, 8455, 8508, 8750, 8886, 8988, 9083, 9241, 9305]
```

2026-11-18 7,487 → 2026-12-17 9,305（+1,818）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `b962d11d5454` · [字段定义](../../DATASET.md)*
