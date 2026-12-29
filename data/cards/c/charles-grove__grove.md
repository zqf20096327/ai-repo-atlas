# charles-grove/grove

⭐ 115 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/charles-grove/grove) · [官网](https://grovely.xyz) · 个人维护

**日常 AI 工作区工具：从纠正中学习并把结果凭证上链**

开源工作区，覆盖 11 个日常 AI 工具（诈骗信息检查、信件解释、回复撰写、自有文档问答等），并支持用一句话描述自定义工具。核心机制：用户纠正一次后，系统将其转为 lesson，重写工具指令，且仅在未见过的新样本上胜过旧版本才保留；被采纳的回答生成加盐凭证，经 Merkle 批次可密封到 Robinhood Chain，并配有独立 Rust 校验器。引擎为 Node.js+SQLite 单进程，模型调用集中在 server/ai.js。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从纠正学习的进化机制：新版本须通过未见过样本的测试才上线
- 凭证可密封到 Robinhood Chain，任何人可验证
- 独立 Rust 校验器，不依赖 Grove 自身代码
- 支持自有文档问答并给出原文出处

## 适用场景

- 检查可疑消息是否为诈骗并解释信件内容
- 基于自己的文件提问并获得原文出处
- 为团队部署一个共享 API key 的日常 AI 工具站

## 场景标签

`AI 助手` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L11: Grove is an open source workspace for everyday AI jobs: checking a message for scams, explaining a letter, writing 
> L70: - `server/ai.js` is the only file that talks to a model. The default is `claude-opus-5-6`; change it with `GROVE_MO

## 星数曲线

```mermaid
xychart-beta
    title "charles-grove/grove 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 109 --> 116
    line [110, 111, 112, 114, 115, 115]
```

2026-12-24 110 → 2026-12-29 115（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f5b38af65a59` · [字段定义](../../DATASET.md)*
