# lennix1337/Genexus18MCP

⭐ 50 · C# · MIT · 推送 2026-12-22 · [GitHub](https://github.com/lennix1337/Genexus18MCP) · [官网](https://www.npmjs.com/package/genexus-mcp) · 个人维护

**让 Claude/Cursor 等 AI 客户端直接读写 GeneXus 知识库的 MCP 服务器**

面向 GeneXus 开发者的 MCP 服务器：通过原生 GeneXus SDK（16/17/18/Evolution 3）及 reflection/COM 驱动（旧版本基础兼容）直接读取、编辑、构建和重构知识库对象，不依赖解析副本。提供 60 个工具（新装默认 20 个 standard 配置），覆盖对象检索、代码编辑、数据模型、构建与 GXtest、影响分析、XPZ 导出与 GXserver 同步等。一条 npx 命令安装，init 过程自动检测并注册已装的 AI 客户端；仅支持 Windows，需本地安装 GeneXus。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 经原生 GeneXus SDK 的真实读写与校验，非文本补丁方式
- 60 个 MCP 工具覆盖检索、编辑、数据模型、构建/测试/部署、重构与版本管理
- init 一条命令自动检测并注册 Claude Desktop/Code、Cursor、Antigravity 等 11 种客户端
- 支持版本钉扎与面向企业 ASR 策略的固定路径安装器

## 适用场景

- 用自然语言查询 GeneXus 知识库中的对象、规则与调用关系
- 在 AI 对话中直接添加规则、编辑事务结构并触发构建/重组
- 重构前检查影响半径、跨知识库重命名、比较对象
- 在 CI 管道中与 GXserver 做团队开发同步

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: **The problem:** AI assistants can't see or change a GeneXus Knowledge Base, so every question about your KB and ev
> L24: **GeneXus MCP Server** lets AI agents — Claude Desktop, Claude Code, Cursor, Antigravity, and any MCP-compatible cl
> L37: A quick map of what the agent can do against your real KB through the **60 tools** (details in Tool Surface; new in

## 星数曲线

```mermaid
xychart-beta
    title "lennix1337/Genexus18MCP 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-27", "2026-12-04", "2026-12-23"]
    y-axis "stars" 46 --> 51
    line [47, 48, 49, 50, 50]
```

2026-11-24 47 → 2026-12-23 50（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `6e1f74de2790` · [字段定义](../../DATASET.md)*
