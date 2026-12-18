# daugf2527/maiyulao-cad

⭐ 397 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/daugf2527/maiyulao-cad) · [官网](https://github.com/daugf2527/maiyulao-cad) · 个人维护 · 中文 README

**AI Agent 的 DWG/DXF 看图与算量工具：纯 Rust MCP 服务与 CLI**

以纯 Rust 单文件二进制提供的 DWG/DXF 读取、绘制、编辑、算量与审图工具，无需 AutoCAD 或 ODA，本地离线运行。核心能力包括嵌套块展开算量并导出 CSV、假尺寸审计（比对几何锚距与标注文本）、图纸版本 diff 与云线批注、可检索的矢量 PDF 输出、GIS 瓦片生成。通过内置 MCP server 与 7 个 CLI 动词接入 Claude Code、Cursor 等 AI 工具，供 Agent 解析与解读图纸。提供 curl 安装脚本，支持 Win/Mac/无头 Linux/Docker/Android。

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

- 纯 Rust 单文件二进制，本地离线运行，原生内置 MCP server
- BOM 算量：嵌套块/管线长度统计并导出 UTF-8-SIG CSV
- 假尺寸审计：比对 DIMENSION 几何锚距与显示文本
- 3-tier 空间语义 diff 与云线批注回写到新 .dwg/.dxf 副本

## 适用场景

- 让 AI Agent 读取 CAD 图纸并统计门窗数量、墙长与房间净面积
- 审计图纸中被手工改写的假尺寸并生成批注文件
- 无变更记录时对比两个版本图纸并输出红线 PDF
- 将无头 Linux 服务器上的 DWG 批量转为矢量 PDF 或目录索引

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L4: **No AutoCAD · No ODA · Standalone Rust Binary · Local Offline Runtime · Native Built-in MCP Server**
> L80: |**AI Agent Experience**|Fragile Windows COM|Custom Python glue needed|Pixel-only guessing|✅ **Built-in Pure-Rust M

## 星数曲线

```mermaid
xychart-beta
    title "daugf2527/maiyulao-cad 星数(近 7 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 0 --> 433
    line [28, 46, 48, 50, 56, 114, 397]
```

2026-12-10 28 → 2026-12-18 397（+369）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `ce277adc60b3` · [字段定义](../../DATASET.md)*
