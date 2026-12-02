# microsoft/DataFactory.MCP

⭐ 47 · C# · MIT · 推送 2026-11-19 · [GitHub](https://github.com/microsoft/DataFactory.MCP) · [官网](https://www.nuget.org/packages/Microsoft.DataFactory.MCP/) · 组织维护

**让 AI 客户端通过 MCP 接口发现和管理 Microsoft Fabric 资源**

微软开源的 Model Context Protocol 服务器，通过标准化 MCP 接口提供 Microsoft Fabric 资源的发现与信息检索工具：覆盖 Azure AD 交互式/服务主体认证、网关、连接、工作区、数据流、管道、Copy Job、Airflow Job 与容量的增删改查、运行、监控与调度。通过 NuGet 分发，配置于 VS Code / Visual Studio 的 MCP 设置即可在 IDE 聊天界面中使用；另提供面向 Claude Project 与 ChatGPT 的可选技能文件。需 .NET 10.0 及以上运行环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过官方 MCP C# SDK 构建，NuGet 分发，IDE 内自动下载
- 覆盖 Fabric 网关/连接/数据流/管道/Copy Job/Airflow Job 全套管理工具
- 支持交互式与服务主体两种 Azure AD 认证方式
- 在 VS Code 聊天界面内渲染交互式表单资源

## 适用场景

- 在 IDE 的 MCP 聊天界面中用自然语言查询 Fabric 工作区与连接
- 通过对话创建、运行和调度 Fabric 管道与 Copy Job
- 管理网关与数据流并触发数据流刷新
- 为 Claude/ChatGPT 项目加载 Data Factory 操作知识文件

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: A Model Context Protocol (MCP) server for Microsoft Fabric resource discovery and information retrieval. This server
> L22: - 🔧 **MCP Protocol**: Built using the official MCP C# SDK
> L79: - .NET 10.0 or later

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/DataFactory.MCP 星数(近 3 点)"
    x-axis ["2026-10-29", "2026-11-08", "2026-12-02"]
    y-axis "stars" 44 --> 48
    line [45, 47, 47]
```

2026-10-29 45 → 2026-12-02 47（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `14bdc390e82b` · [字段定义](../../DATASET.md)*
