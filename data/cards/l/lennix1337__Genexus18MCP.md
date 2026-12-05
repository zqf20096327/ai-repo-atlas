# lennix1337/Genexus18MCP

⭐ 50 · C# · MIT · 推送 2026-12-04 · [GitHub](https://github.com/lennix1337/Genexus18MCP) · [官网](https://www.npmjs.com/package/genexus-mcp) · 个人维护

**让 Claude/Cursor 等 AI 客户端直接读写 GeneXus 知识库的 MCP 服务器**

面向 GeneXus 开发者的 MCP 服务器：通过原生 GeneXus SDK（16/17/18/Evolution 3）或反射/COM 驱动（8/9/15 等旧版）让 AI 代理读取、编辑、分析知识库对象，覆盖 60 个工具（新装默认 20 个 standard 档），包括对象检索、规则与事件编辑、事务建模、构建与 reorg、GXtest 运行、跨库重命名、XPZ 导入导出与 GXserver 同步。安装器一条 npx 命令完成，并自动注册检测到的 AI 客户端；另提供固定路径的企业安装脚本以适配 ASR/Defender 策略。仅支持 Windows 且需本地已装 GeneXus。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 60 个工具覆盖探索、编辑、建模、构建、重构、版本管理
- 原生 SDK 写入真实 GeneXus 代码路径，非文本拼接
- 一条 npx 命令安装并自动注册多个 AI 客户端
- 旧版 GeneXus 经 com-gxpublic 与 dotnet-reflection 驱动做基础兼容

## 适用场景

- 用自然语言查询和修改 GeneXus 知识库对象
- 在聊天里构建、reorg 并运行 GXtest
- 重构前评估改动影响范围（调用链与 blast radius）
- 通过 GXserver 同步接入团队开发与 CI 流程

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L16: **The problem:** AI assistants can't see or change a GeneXus Knowledge Base, so every question about your KB and ev
> L24: **GeneXus MCP Server** lets AI agents — Claude Desktop, Claude Code, Cursor, Antigravity, and any MCP-compatible cl
> L37: A quick map of what the agent can do against your real KB through the **60 tools** (details in Tool Surface; new in

## 星数曲线

```mermaid
xychart-beta
    title "lennix1337/Genexus18MCP 星数(近 11 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-23", "2026-11-25", "2026-11-27", "2026-12-04", "2026-12-05"]
    y-axis "stars" 38 --> 51
    line [40, 39, 42, 43, 45, 46, 47, 48, 49, 50, 50]
```

2026-11-02 40 → 2026-12-05 50（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `b4a5175ad488` · [字段定义](../../DATASET.md)*
