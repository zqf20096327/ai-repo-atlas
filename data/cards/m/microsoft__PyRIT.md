# microsoft/PyRIT

⭐ 5,504 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/microsoft/PyRIT) · [官网](https://microsoft.github.io/PyRIT/) · 组织维护

**微软开源的生成式 AI 系统安全红队测试工具包**

PyRIT（Python Risk Identification Tool for generative AI）用于通过自动化扫描、自适应多轮攻击和人工引导测试，发现生成式 AI 系统的安全与安全弱点。包含命令行扫描器、浏览器图形界面（CoPyRIT GUI）和可扩展的 Python 框架三部分，可组合组件构建自定义红队流程。由 Microsoft AI Red Team 与开源社区维护，提供官网文档、Discord 社区与白皮书，并通过 CITATION.cff 提供论文引用信息。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 命令行扫描器支持可重复评估
- CoPyRIT GUI 在浏览器中交互式测试并查看结果
- 支持 OpenAI 兼容 API 与内置 targets，可选安装 LiteLLM 适配器扩展更多 provider
- 通过 HTTP、WebSockets、Playwright 浏览器自动化或自定义 targets 测试完整应用

## 适用场景

- 对生成式 AI 系统做自动化安全与安全扫描
- 构建自定义多轮攻击的红队测试流程
- 在浏览器中交互式探查 AI 系统并审查结果

## 场景标签

`模型评测` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L7: PyRIT (Python Risk Identification Tool for generative AI) is an open-source toolkit
> L12: PyRIT brings a command-line scanner, a graphical interface, and an extensible
> L34: - **Python framework:**

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/PyRIT 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 5189 --> 5532
    line [5217, 5245, 5259, 5275, 5282, 5291, 5300, 5319, 5335, 5340, 5344, 5351, 5361, 5370, 5385, 5390, 5399, 5402, 5414, 5430, 5438, 5448, 5453, 5458, 5461, 5494, 5504]
```

2026-12-02 5,217 → 2027-01-01 5,504（+287）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `61e47f53a98f` · [字段定义](../../DATASET.md)*
