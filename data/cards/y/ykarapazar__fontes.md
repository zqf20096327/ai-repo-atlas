# ykarapazar/fontes

⭐ 44 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/ykarapazar/fontes) · [官网](https://ykarapazar.github.io/fontes/) · 个人维护

**给 AI 应用接入 130 个辖区法院与政府网站的 MCP 服务器**

Fontes 是一个开源 MCP 服务器，让 AI 应用实时检索 130 个辖区及国际法院的判例与立法，每个结果附带原始来源链接；支持按过去日期查询法律文本（13 个国家来自官方发布者，其余经 Lexifina 记录，覆盖另 86 个国家）。提供九个固定的研究工具，辖区作为参数。以 PyPI 包发布，通过 uvx 或安装包接入 Claude Desktop、Cursor、VS Code 等本地 MCP 客户端。处于 Beta 阶段，不做批量下载或本地缓存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 实时读取法院与政府官方网站，结果附原始 URL
- 支持 130 个辖区及国际法院，覆盖状态每日检查
- 通过 Lexifina 记录提供过去日期的法律文本与 86 个国家的立法
- 九个固定工具，辖区为参数，Apache 2.0、Python 实现

## 适用场景

- 让 Claude Desktop 等客户端直接检索各国最高法院判决
- 查询某法条在特定历史日期的生效文本及修订记录
- 律师和研究者用自然语言检索带官方出处的法律依据

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: Fontes is a free, open-source MCP server. It lets your AI app **look up court decisions and
> L9: publisher) elsewhere, and read legislation from 86 more countries through Lexifina. It is a standard Model Context P
> L23:  jurisdiction is a parameter, so adding countries does not add tools. Python, Apache 2.0.

## 星数曲线

```mermaid
xychart-beta
    title "ykarapazar/fontes 星数(近 10 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-10", "2026-12-15", "2026-12-23", "2026-12-26"]
    y-axis "stars" 22 --> 46
    line [24, 30, 33, 38, 39, 40, 42, 43, 44, 44]
```

2026-11-28 24 → 2026-12-26 44（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `68443043c456` · [字段定义](../../DATASET.md)*
