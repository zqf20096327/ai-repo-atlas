# SergiuDeveloper/OpenAristotle

⭐ 28 · Prolog · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/SergiuDeveloper/OpenAristotle) · [官网](https://open-aristotle.com) · 个人维护

**给 AI agent 提供可验证逻辑推理的知识库（Prolog+API+MCP）**

从 Wikipedia 文章中用语言模型抽取逻辑事实，构建开放知识库；回答由 SWI-Prolog 逻辑引擎推导而非模型直接生成，每个答案附证明树并溯源到具体文章版本。通过免费 API、MCP 服务器（已收录 MCP Registry）、SPARQL 端点对外提供；知识库发布在 Hugging Face，每条事实经 check.py 校验并在 PR 中检查。以医学为首个领域，自称研究项目，注明事实可能有误、不构成医疗建议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SWI-Prolog 引擎推导答案，附带证明树与事实来源追溯
- API + MCP 服务器接入，MCP 服务器收录于官方 MCP Registry
- 知识库发布在 Hugging Face，每次合并后更新，支持 SPARQL/RDF/Turtle
- 查询只读、沙箱化，有时间与内存限制，输出确定性

## 适用场景

- 让 AI 助手通过 MCP 查询并引用可溯源的事实
- 对医学领域做多跳逻辑推理查询
- 研究神经符号化问答与知识表示形式化

## 场景标签

`知识图谱` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L38: An open, **fully symbolic** knowledge base you can reason over: neuro-symbolic AI built for safety. AI reads articl
> L43: A knowledge base stores facts. OpenAristotle also **reasons** over them with a logic engine (SWI-Prolog), so it ans
> L35: - **2026-12-10** · OpenAristotle launches, with a free API and an MCP server listed in the official MCP Registry.

## 星数曲线

```mermaid
xychart-beta
    title "SergiuDeveloper/OpenAristotle 星数(近 12 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 28
    line [11, 13, 14, 15, 16, 17, 18, 20, 21, 24, 27, 27]
```

2026-12-10 11 → 2027-01-02 27（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `deac47cbd449` · [字段定义](../../DATASET.md)*
