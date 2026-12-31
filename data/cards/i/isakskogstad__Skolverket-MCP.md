# isakskogstad/Skolverket-MCP

⭐ 14 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/isakskogstad/Skolverket-MCP) · [官网](https://skolverket-mcp.onrender.com/) · 个人维护

**让 AI 助手查询瑞典教育局公开数据的 MCP 服务器**

连接瑞典国家教育局（Skolverket）三个公开 API 的 MCP 服务器，提供 31 个工具、5 个提示模板和 4 个资源，覆盖课程大纲、学校统计、招生分数、成人教育等数据的查询与解析。无需 API key 与账号，只读数据。提供公共托管地址可直接接入，也可本地通过 npx 运行，支持 Claude Code、Codex、Claude Desktop、Cursor、ChatGPT 等 MCP 客户端；本地运行需 Node.js 20+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 31 个工具覆盖 Skolverket 三个公开 API（Syllabus/Planned Educations/Skolenhetsregistret）
- 提供公共托管服务器 URL，无需安装即可接入
- 支持 Claude Code、Codex、Claude Desktop、Cursor 等多种 MCP 客户端
- 5 个提示模板（分析课程、比较学校、查找教育项目等）

## 适用场景

- 教师查询课程评分标准并请求评估任务建议
- 学生和家长查找附近学校与专业录取分数
- 调查员和记者检索学校运营方与全国统计数据

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: Ge din AI-assistent direkt tillgång till Skolverkets öppna data. Skolverket MCP är en MCP-server som låter Claude Co
> L235: Servern har **31 verktyg**, 5 promptmallar och 4 resurser, fördelade på Skolverkets tre öppna API:er. Fullständig 
> L80: Med en lokal server slipper du väntetiden när den publika servern har somnat, och du är inte beroende av att den är

## 星数曲线

```mermaid
xychart-beta
    title "isakskogstad/Skolverket-MCP 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-07", "2026-12-31"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-02 13 → 2026-12-31 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `b9f6eee4697c` · [字段定义](../../DATASET.md)*
