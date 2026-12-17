# daugf2527/maiyulao-cad

⭐ 114 · Rust · MIT · 推送 2026-12-16 · [GitHub](https://github.com/daugf2527/maiyulao-cad) · [官网](https://github.com/daugf2527/maiyulao-cad) · 个人维护 · 中文 README

**供 AI agent 读写与审图 DWG/DXF 的纯 Rust MCP 服务器与 CLI**

单文件 Rust 二进制形式的 DWG/DXF 处理工具，提供 CLI 与内置 MCP 服务器两种接入方式，供 Claude Code、Cursor 等 AI agent 调用。功能包括几何检查、块计数与长度算量（BOM）、闭合区域净面积计算、假尺寸审图（比对几何距离与标注文字）、版本 diff 与红线云回写、矢量 PDF/ JPG 渲染、GIS 瓦片生成、文件夹索引与正则查询。100% 本地离线运行，依赖仅 libc/libm，不要求安装 AutoCAD 或 ODA。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置纯 Rust MCP 服务器，CLI 与 MCP 共享 7 个核心动词
- 递归展开嵌套 INSERT/XREF 的块计数与管线长度算量，导出 UTF-8-SIG CSV
- audit 命令比对标注几何距离与显示文字以捕获被篡改尺寸
- 非破坏性批注回写：AI 审图标注写入 AI_REVIEW_NOTES 图层的新文件副本

## 适用场景

- 让 AI agent 读取 DWG 图纸统计门窗数量、墙长与房间净面积
- 审图时自动发现手改的假尺寸并生成红线批注
- 对比两个版次图纸的差异并输出红线 PDF
- 无 GUI 的 Linux 服务器上批量解析与检索 DWG 文件

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: ### Draw, edit, measure and review DWG and DXF files with your AI agent
> L4: **No AutoCAD · No ODA · Standalone Rust Binary · 100% Local & Air-Gapped · Native Built-in MCP Server**
> L66: A **standalone Rust binary** reads DWG and DXF files directly. You can inspect the geometry, review measurement evi

## 星数曲线

```mermaid
xychart-beta
    title "daugf2527/maiyulao-cad 星数(近 6 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 20 --> 122
    line [28, 46, 48, 50, 56, 114]
```

2026-12-10 28 → 2026-12-17 114（+86）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `ae96806dad9e` · [字段定义](../../DATASET.md)*
