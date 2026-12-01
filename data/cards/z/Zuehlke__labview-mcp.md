# Zuehlke/labview-mcp

⭐ 174 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/Zuehlke/labview-mcp) · 组织维护

**让 AI 客户端经 MCP 读写并运行本机 LabVIEW 代码**

通过 LabVIEW 自带的 gRPC 服务器（ni/grpc-labview）与 ActiveX 接口驱动本机运行的 LabVIEW（2020 及以上版本），将其能力以 MCP 工具形式暴露给 AI 客户端：把 VI 框图转成文本供读取、生成并保存 .vi、就地编辑、运行 VI 并回读输出、执行构建规范，并提供基于 pylabview 的第二引擎读写无需 LabVIEW 许可。写操作带 destructiveHint 需确认。定位为研究级，未做生产验证，建议在副本上操作。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 读取/写入/编辑/运行/构建 LabVIEW VI 的 MCP 工具集
- 双引擎：LabVIEW AIXML 负责创建，内置 pylabview 引擎无需 LabVIEW 许可即可编辑与读取
- Claude Code 插件市场一键安装，附带 8 个 LabVIEW 专用 agent
- 只读工具带 readOnlyHint 可放行，写操作每次需确认

## 适用场景

- 让 AI 助手读懂并解释现有 VI 项目代码
- 通过对话生成满足需求的 .vi 文件
- 为已有 VI 添加错误处理等就地修改
- 把库或项目自动生成带结构图的 Word 文档

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L15: **An AI assistant that can read, write and run the LabVIEW code on your machine.**
> L63: LabVIEW MCP borrows the IDE's own hands. It drives a running LabVIEW, any version from 2020 (older not tested) on, 
> L64: MCP, so a VI becomes something an assistant can read as text and

## 星数曲线

```mermaid
xychart-beta
    title "Zuehlke/labview-mcp 星数(近 25 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 63 --> 184
    line [80, 82, 92, 93, 94, 73, 122, 129, 133, 137, 138, 139, 150, 153, 154, 156, 158, 160, 161, 163, 168, 170, 172, 174, 174]
```

2026-10-29 80 → 2026-12-01 174（+94）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `bce001d73c54` · [字段定义](../../DATASET.md)*
