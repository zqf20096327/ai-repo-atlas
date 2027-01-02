# tomcounsell/ai

⭐ 33 · Python · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/tomcounsell/ai) · [官网](https://valorengels.com) · 个人维护

**面向团队的 AI 产品经理与工程师代理：跑 backlog 并交付软件**

Valor Engels 是 Yudame 的 AI 产品经理与工程师代理，本仓库即其本体，每客户端独立安装。工作方式：共享 backlog Sheet 排序想法并通过 ready check；变更经规划、批评、构建、测试、评审流程，批评与评审由未参与编写的全新会话执行，测试与评审通过后合并；聊天与 Google Meet/Zoom 通话中响应消息并回报。关键机制是模型之外确定性内核持有权威：限制任务效果、计量支出、记录 append-only 台账、可即时无损停止任何任务。效果分 read/propose/act 三级授权，设计假设映射到已发表的对齐研究。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型外确定性内核：效果上限、支出计量、append-only 台账、即时无损停止
- read/propose/act 三级效果分类与最小权限授权
- 每条修正记录一次并由后续所有任务读取，决策日志不可被代理改写
- 崩溃后从日志恢复，不丢失工作进度

## 适用场景

- 让 AI 代理接管团队 backlog 排序与需求就绪检查
- 在团队聊天与通话中代为响应并跟进交付
- 以可控、可纠正的代理框架承担客户端软件构建

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L6: Valor Engels is an AI product manager and engineer at Yudame, built and directed by Tom Counsell. He works in a team
> L19: This repository is Valor himself. Each client gets its own Mac and its own install. A deterministic kernel outside 

## 星数曲线

```mermaid
xychart-beta
    title "tomcounsell/ai 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-21", "2027-01-02"]
    y-axis "stars" 30 --> 34
    line [31, 32, 33, 33]
```

2026-12-04 31 → 2027-01-02 33（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `e353a29d063f` · [字段定义](../../DATASET.md)*
