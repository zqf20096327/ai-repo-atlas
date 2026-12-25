# 9931666/dsh-plugin-roundtable

⭐ 19 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/9931666/dsh-plugin-roundtable) · 个人维护 · 中文 README

**DeepSeek Harness 插件：把会话组织成多专家圆桌会议**

DeepSeek Harness 的插件，在会话中加入可视化圆桌会议流程：用户提交议题后，主持人（DeepSeek）在拓扑画布上拉起多个可恢复的专家子代理节点，以主持人主导/平等辩论/红队三种协作模式组织讨论，经聚合网关合并发言；遇分歧时生成人工决策卡暂停会议。附带对抗评审流程（最多 3 轮复评）、活动轮次与文本估算断路器、知识库摘要缓存与会议状态持久化。专家节点可绑定不同厂商模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 拓扑画布实时可视化：主持人锚点、专家环形节点、聚合网关与有向边
- 三种协作模式：主持人主导、平等辩论、红队对抗
- 对抗评审闭环：观点三态裁决、分级证据、最多 3 轮复评与 Markdown 导出
- 活动轮次+文本估算断路器与知识库摘要缓存控制成本

## 适用场景

- 让多个专家 AI 围绕一个议题多轮辩论后再交付决策
- 对已定方案做红队式找缺陷评审并跟踪修复复评
- 会议全程导出为 Markdown 归档或贴入 GitHub issue

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L4:  DeepSeek Harness plugin
> L13: > You only bring the topic. DeepSeek becomes the captain: it brings up a ring of expert nodes on the topology canva
> L21: |**Durable subagent experts**|Every expert is an independent, resumable subagent that joins with the *Global Charte

## 星数曲线

```mermaid
xychart-beta
    title "9931666/dsh-plugin-roundtable 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-18", "2026-12-25"]
    y-axis "stars" 14 --> 20
    line [15, 16, 17, 18, 19, 19]
```

2026-11-26 15 → 2026-12-25 19（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `8e724fe41ff0` · [字段定义](../../DATASET.md)*
