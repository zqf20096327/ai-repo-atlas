# stuinfla/ruvnet-brain

⭐ 88 · JavaScript · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/stuinfla/ruvnet-brain) · [官网](https://isovision.ai/ruvnet-brain/) · 个人维护

**给 Claude Code 接入 RuvNet 生态源码检索的本地知识库插件**

由公共 RuvNet 源码与文档构建的本地知识包，通过 Claude Code / Codex 原生插件形式提供 search_ruvnet MCP 工具、技能与生命周期钩子，使编码助手以真实源码为依据回答与构建，而非依赖记忆的 API；查询时结合路由、词法与向量检索及重排，返回带仓库/文件路径的源证据。附带本地控制台 RNBC 用于检查安装环境与更新，本地检索不依赖外部嵌入 API 及密钥。支持 macOS、Linux、Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 MCP 工具 search_ruvnet 提供源码级检索，结果标注仓库与文件路径
- 本地 RVF 知识存储，检索无需外部嵌入 API 或其密钥
- 区分证据类别：设计提案与实现答案分别标注
- RNBC 控制台与 --doctor、更新回执用于核查实际安装与执行状态

## 适用场景

- 让 Claude Code 在 RuvNet 生态（Ruflo/RuVector/AgentDB/SPARC 等）中查找并引用真实实现
- 以自然语言描述需求，定位合适的构建块及其源码位置
- 检查插件安装、钩子投递与更新是否实际生效

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L12: **A source-grounded companion for Claude Code and Codex that helps you find and use Reuven Cohen's (rUv's) RuvNet e
> L47:  `search_ruvnet` MCP tool, skills and lifecycle hooks that encourage source-grounded work.
> L141: Public source is indexed into local RVF stores. At query time, the reader combines routing

## 星数曲线

```mermaid
xychart-beta
    title "stuinfla/ruvnet-brain 星数(近 11 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-14", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05"]
    y-axis "stars" 76 --> 89
    line [82, 77, 83, 84, 85, 84, 85, 86, 87, 88, 88]
```

2026-11-02 82 → 2026-12-05 88（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `96375eec2f16` · [字段定义](../../DATASET.md)*
