# McReaper/t7_companion

⭐ 11 · Go · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/McReaper/t7_companion) · 个人维护

**给 AI agent 提供 BO3 模组知识、技能与工具链的 MCP 伴侣**

以 Claude Code 插件与通用 MCP 服务器（t7kb）形式发布，把 BO3 模组社区十年的知识打包为可检索数据库（每条带来源与 URL），并按脚本、地图、编译、僵尸 AI、着色器等手艺提供技能文件。工具侧提供 GDT 查找/校验/编辑、headless 构建、Radiant 集成、shader 反编译、zone 分析与游戏日志读取；构建功能仅限 Windows。数据库约 0.8 GB 下载、解压约 3.3 GB，完全离线运行；skills 目前仅 Claude Code 加载，其他 MCP 客户端只能用知识库与工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 带来源与可靠性标注的离线知识库检索（约 3.3 GB 数据库）
- 18 类模组技能（SKILL.md），目前仅 Claude Code 客户端加载
- GDT 校验/编辑、headless 构建、Radiant 驱动、shader 反编译等 MCP 工具
- 所有工具亦可作为 t7kb CLI 命令使用

## 适用场景

- 让 AI agent 检索 BO3 模组资料并引用带来源的答案
- 用自然语言驱动地图创建、编译、打光与链接的完整流程
- 在链接前检查 GDT 损坏引用、缺失文件与重复项
- 从成品 shader 反编译出 HLSL 作为自定义起点

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L27: - **A knowledge base it searches before answering** — wikis, forums, Discord, Treyarch's scripts, tutorials and the
> L71: > subgraph SRV["t7kb MCP server"]

## 星数曲线

```mermaid
xychart-beta
    title "McReaper/t7_companion 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-31 11 → 2027-01-02 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `aa93979c747a` · [字段定义](../../DATASET.md)*
