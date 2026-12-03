# EdwardAThomson/NovelWriter

⭐ 89 · Python · MIT · 推送 2026-10-31 · [GitHub](https://github.com/EdwardAThomson/NovelWriter) · 个人维护

**帮作者用 LLM 生成世界观、大纲与章节的小说写作应用**

基于 Tkinter 的 Python 桌面应用，面向小说与短篇创作者，覆盖 8 大类型（科幻/奇幻/历史/恐怖/悬疑/言情/惊悚/西部）的世界观、阵营、角色与场景生成。提供两条工作流：GUI 分步流程（参数→背景→结构→场景→成稿）和 multi-agent 编排的全自动流程，带场景/章节/批次三级质量评审。通过统一接口路由到托管 API 或本地 CLI 工具；运行需在 .env 配置对应 API key，要求 Python 3.12+。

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

- 8 大类型各自专用的阵营/角色/世界观生成器
- multi-agent 编排与一致性、质量控制 agent
- 统一 multi-backend 接口：托管 API 与本地 CLI（codex/gemini/claude）
- GUI 分步与全自动两种生成工作流

## 适用场景

- 分步生成小说设定、大纲与章节草稿
- 全自动批量生成十万字级长篇
- 对不同项目按成本/延迟混搭 API 与本地 CLI 后端
- 用质量评审系统跟踪章节质量趋势

## 场景标签

`AI 写作` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: NovelWriter is a comprehensive Python application designed to assist authors in writing novels and short stories acr
> L46: Running this code requires API keys for the specific LLMs you intend to use (e.g., an **OpenAI API key** for GPT mo
> L74: - **Multi-Backend LLM Interface**: Unified interface for API backends and local CLI tools (Codex, Gemini, Claude)

## 星数曲线

```mermaid
xychart-beta
    title "EdwardAThomson/NovelWriter 星数(近 7 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-14", "2026-12-02", "2026-12-03"]
    y-axis "stars" 81 --> 90
    line [82, 84, 82, 87, 88, 89, 89]
```

2026-10-31 82 → 2026-12-03 89（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `a11947b57207` · [字段定义](../../DATASET.md)*
