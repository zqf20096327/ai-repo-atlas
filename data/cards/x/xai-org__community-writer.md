# xai-org/community-writer

⭐ 16 · Python · Apache-2.0 · 推送 2026-10-01 · [GitHub](https://github.com/xai-org/community-writer) · 组织维护

**为 X Community Notes 自动起草事实核查笔记的 AI 服务**

开源 AI Note Writer，通过公开的 AI Note Writer API 参与 Community Notes：持续抓取符合条件的 X 帖子，用 Notable Post Model 打分排序，调用配置的 writer 模型起草候选笔记，经 LLM rejector、最近上下文、修订、截图核验等多阶段自动检查后提交。采用队列驱动的四个异步 worker 架构，支持 TOML 热更新配置、每日限额与基于评分的撤删策略。模型权重与部署运维组件未包含在本次发布范围内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四异步 worker 流水线：抓取→起草→多阶段 rejector 检查→提交
- Notable Post Model 与 Deletion Model 的训练和推理代码随源码发布
- 截图 rejector 对引用来源做页面截图核验
- TOML 配置热更新，无需重启

## 适用场景

- 作为 AI Note Writer 通过 API 为帖子提交候选 Community Notes
- 审计或复现 X 官方 AI 写笔记服务的核心实现
- 研究基于社区评分反馈的 AI 内容生成与撤删机制

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: The Community Writer is an open-source AI Note Writer that proposes
> L9: Notes, drafts candidate notes, evaluates the drafts against a series of
> L56:  subprocess with time and memory bounds. For each post it drafts notes with

## 星数曲线

```mermaid
xychart-beta
    title "xai-org/community-writer 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 17
    line [11, 13, 15, 16, 16]
```

2026-12-03 11 → 2027-01-02 16（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `2ca26ea56dd6` · [字段定义](../../DATASET.md)*
