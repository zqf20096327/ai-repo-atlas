# Cosmo-Loop/action-gate

⭐ 3 · TypeScript · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/Cosmo-Loop/action-gate) · [官网](https://cosmoax.pages.dev) · 组织维护 · 中文 README

**给业务系统 AI copilot 加审批门的执行管控库**

一个面向 LLM copilot 与 AI agent 的开源管控库（harness）：模型输出被转成带引用的 proposal，经过确定性规则门控——按 RBAC/scope 校验工具调用权限、写操作强制人工确认、回答逐句对照工具返回值做 grounding 检查并输出审计链。核心不依赖特定框架，catalogue、决策函数、模型均由宿主应用注入；仓库附带参考宿主（合成工厂系统）、Studio 控制台、187 例对抗性 bench 及录制回放。门控只查成员与存在性、不查语义，答案侧为词法比较。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每次工具调用按用户/scope 做 RBAC 校验，失败返回稳定 reason code
- 写操作在人工确认前不执行，判定确定性：同输入同结果
- 回答按引用做词法 grounding 检查，无引用的声明被丢弃（UNGROUNDED/FABRICATED）
- 内置 187 例对抗性 bench（npm run bench）与离线回放

## 适用场景

- 给业务系统里的 AI copilot 加权限门与人工确认环节
- 防止 agent 在无人工批准时执行写操作
- 审计每条 AI 提议、判定与执行的完整记录
- 对模型输出做基于引用的答案核验

## 场景标签

 · 领域:AI 安全与治理/agent 执行管控

## 证据(README 行号)

> L37: **It does not need Cosmo AX.** Nothing in the core knows that framework: the catalogue, the decision function, the 
> L113: What you install is the gate and the loop. `runAgent` takes a request, lets the model propose, judges every propos

## 星数曲线

```mermaid
xychart-beta
    title "Cosmo-Loop/action-gate 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-19"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-13 3 → 2026-12-19 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `0f5b19884310` · [字段定义](../../DATASET.md)*
