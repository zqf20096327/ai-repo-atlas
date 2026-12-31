# ClementRingot/LISA

⭐ 12 · ABAP · MIT · 推送 2026-12-29 · [GitHub](https://github.com/ClementRingot/LISA) · [官网](lisa.abaper.app) · 个人维护

**面向 ABAP 开发者的 SAP 对象翻译 MCP 服务器**

LISA 是一个 Model Context Protocol 服务器，让 Claude、Cursor、VS Code 等 AI 助手通过 3 个工具读取、写入、比较 SAP 仓库对象的翻译（数据元素、域、CDS 视图、消息类、文本池等），后端是一个封装 SAP XCO i18n API 的 ABAP HTTP 服务。认证与 BTP 连接复用 ARC-1 的 @arc-mcp/xsuaa-auth 包。提供两种发行形态：独立 Cloud Foundry MCP 服务器（npm 发布）或 ARC-1 进程内扩展；不含对象发现与传输管理，需配合 ADT MCP 服务器完成完整工作流。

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

- 3 个翻译工具：列出语言、读取文本、写入/更新翻译
- 支持 CDS 实体、数据元素、域、消息类、文本表等多种 SAP 对象类型
- cds_entity 虚拟目标将视图与其 DDLX 元数据扩展合并为单一翻译面
- 启动时探测后端并按系统版本声明各操作支持的类型

## 适用场景

- 在 AI 助手对话中直接翻译 SAP CDS 视图和数据元素的 UI 标签
- 批量脚本化翻译已知对象名与传输请求的 SAP 对象
- 与 ADT MCP 服务器配合完成对象发现、传输创建与翻译的完整流程

## 场景标签

 · 领域:企业软件/SAP 开发工具

## 证据(README 行号)

> L17: **LISA** (Localization & Internationalization Service for ABAP) is a Model Context Protocol (MCP) server that lets 
> L19: For authentication and SAP BTP connectivity it builds on the **same stack as ARC-1** — in fact it **depends on** th

## 星数曲线

```mermaid
xychart-beta
    title "ClementRingot/LISA 星数(近 4 点)"
    x-axis ["2026-12-09", "2026-12-17", "2026-12-30", "2026-12-31"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-09 10 → 2026-12-31 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `70a31b74165a` · [字段定义](../../DATASET.md)*
