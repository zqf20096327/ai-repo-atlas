# leandrodaf/3d-new-era-ai

⭐ 306 · Rust · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/leandrodaf/3d-new-era-ai) · [官网](https://3dneweraai.com) · 个人维护

**Rust 开源家居与户型设计编辑器，内置 MCP 供 AI 操作**

以 Rust 编写的开源家居设计、户型与室内设计编辑器，提供 Windows/macOS/Linux 桌面应用、浏览器版（WebGPU/WebGL）与托管连接器三种使用方式。内置 MCP 服务器（本地 127.0.0.1:7878 或托管地址），Claude、ChatGPT、Cursor 等 MCP 客户端可代为画墙、布置家具、检查照明与人体工学并渲染图片，改动实时显示且可撤销。功能含参数化柜体、用料量计算、水电图、屋顶楼梯生成，可打开 Sweet Home 3D 项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 MCP 服务器，AI 客户端可实时操作设计并渲染图片
- 支持打开 Sweet Home 3D (.sh3d) 项目
- 参数化柜体与 cut_list 导出 CSV/DXF/SVG
- 按 NBR 5410/5626/8160 生成并校验电气与水路图

## 适用场景

- 让 AI 代理按描述画出户型并布置家具渲染效果图
- 计算壁纸、瓷砖、涂料等装修用料清单并导出 CSV
- 在同一户型上绘制电路与水路图并做规范校验
- 从扫描的户型图纸自动识别墙体

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L11: An open-source **home design, floor plan and interior design editor** written in Rust,
> L12: built so that **your AI can design with you**. It ships with a
> L102: **With the desktop app.** The editor serves MCP at `http://127.0.0.1:7878/mcp` while it is

## 星数曲线

```mermaid
xychart-beta
    title "leandrodaf/3d-new-era-ai 星数(近 25 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 27 --> 331
    line [52, 53, 54, 64, 121, 158, 170, 176, 179, 186, 213, 220, 251, 261, 266, 270, 271, 273, 278, 288, 294, 300, 302, 306, 306]
```

2026-11-08 52 → 2026-12-08 306（+254）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `9e6b919ebd41` · [字段定义](../../DATASET.md)*
