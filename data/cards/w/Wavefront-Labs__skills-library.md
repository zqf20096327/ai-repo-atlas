# Wavefront-Labs/skills-library

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/Wavefront-Labs/skills-library) · 组织维护

**面向 AI agent 的开放技能库：按需检索逐步操作方法**

以 category → field → product → skill 组织的专家技能库，收录 51,520 个技能文件（2,686 verified / 31,149 docs-checked / 15,947 draft），每个技能含命令、参数、失败模式与自检，50-150 行。设计为被 agent 询问而非通读：agent 携带约 250 token 的提问协议，检索后打开个别文件照做。提供 MCP 服务器、Agent Skills 连接器、Python CLI 三种接入方式；语义检索需另行下载嵌入文件，否则退回关键词检索。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 51,520 个技能按 29 个类别/586 个领域组织，文件带 review status 与永久 id
- MCP 服务器提供六个工具（library_route/card/get/expand/browse/report）
- 支持 Claude Code hook：每次真实提示前自动查询、不适用时保持静默
- 语义检索与关键词检索并存，后者无需额外依赖

## 适用场景

- 让编码 agent 在操作具体工具前检索对应的分步技能
- 把技能库挂到 MCP 客户端，按任务自动路由到相关技能文件
- 按 category/field/product 目录人工浏览查找操作方法

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: An open library of expert skills and methods for AI agents, organised
> L12: **Review status:** 2,686 verified · 31,149 docs-checked · 1,738 gated · 15,947 draft of 51,520 skills . Drafts are 
> L31: |**Claude Code, or any MCP client**|Run the MCP server: `claude mcp add -e WAVEFRONT_SKILLS_LOCAL=<path to the clon

## 星数曲线

```mermaid
xychart-beta
    title "Wavefront-Labs/skills-library 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `8b41f4c0d6bf` · [字段定义](../../DATASET.md)*
