# SergiuDeveloper/OpenAristotle

⭐ 20 · Prolog · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/SergiuDeveloper/OpenAristotle) · [官网](https://open-aristotle.com) · 个人维护

**给 AI Agent 用的符号化知识库：Prolog 推理、答案可溯源**

从维基百科文章中用语言模型抽取逻辑事实，构建全符号化知识库；推理由 SWI-Prolog 引擎完成而非模型，支持跨文章多跳查询、类继承、计数比较与安全规则检查，每个答案可追溯至具体文章版本。提供 API 与 MCP server 供 AI 助手查询。事实由 AI 抽取、大多未经人工审核，README 声明其为研究项目，不保证事实为真，仅保证推理过程可靠、确定且只读沙箱运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SWI-Prolog 符号引擎推理，答案仅基于事实推导或返回空，不做猜测
- 每个事实带 id 与维基百科修订版本，答案可逐步溯源
- 查询在只读沙箱中运行，限时限内存、禁写入与网络访问
- 每篇文章为独立任务，可通过 coding agents 并行构建知识

## 适用场景

- 让 AI 助手通过 MCP 查询可引用出处的事实性结论
- 对医学等领域做多跳逻辑推理并核查每步依据
- 发现错误事实后单点修正，相关答案立即更新
- 研究神经符号方法在问答基准上的表现

## 场景标签

`知识图谱` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L11: An open, **fully symbolic** knowledge base you can reason over: neuro-symbolic AI built for safety. AI reads articl
> L16: A knowledge base stores facts. OpenAristotle also **reasons** over them with a logic engine (SWI-Prolog), so it ans
> L55: - **For agents too.** Through the MCP server, an AI assistant can look things up and reason over facts it can cite.

## 星数曲线

```mermaid
xychart-beta
    title "SergiuDeveloper/OpenAristotle 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-24"]
    y-axis "stars" 10 --> 19
    line [11, 13, 14, 15, 16, 17, 18, 18]
```

2026-12-10 11 → 2026-12-24 18（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `8a74e32c94a9` · [字段定义](../../DATASET.md)*
