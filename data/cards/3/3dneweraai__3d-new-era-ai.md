# 3dneweraai/3d-new-era-ai

⭐ 452 · Rust · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/3dneweraai/3d-new-era-ai) · [官网](https://3dneweraai.github.io/3d-new-era-ai/) · 组织维护

**对话驱动的开源家居设计与户型编辑器，内置 MCP 服务器**

Rust 编写的家居设计与户型编辑器，支持画墙、门窗、楼梯、多层与屋顶，按真实尺寸摆放家具，定制橱柜并输出切割清单，渲染照片、平面图与漫游视频，并按建筑规范检查通行、轮椅通道与采光。通过内置 MCP 服务器接入 Claude、ChatGPT 等客户端，由 AI 代理实时绘图与布置，也可手动编辑，提供桌面安装包、浏览器版与源码构建三种途径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 MCP 服务器，AI 客户端可在本地编辑器上实时绘制与布置
- 按建筑规范检查采光、通行与轮椅通道，并给出修正建议
- 输出 PDF/SVG/PNG/DXF/GLB/OBJ 多种格式与材料购物清单
- 支持多人协作、HTTP API 插件及版本对比

## 适用场景

- 从扫描的户型图生成并布置整套住宅设计
- 让 AI 代理代为画墙、摆家具并渲染效果图
- 定制橱柜并生成施工所需的切割清单
- 导出 DXF 给 CAD 工具继续深化设计

## 场景标签

 · 领域:建筑设计/桌面工具

## 证据(README 行号)

> L142: The editor has a Model Context Protocol server inside:
> L236: No AI app? The editor has an assistant of its own, in the panel that opens with it (the
> L25: it happens, and any of them goes back with Ctrl+Z. You can keep drawing by hand at the same

## 星数曲线

```mermaid
xychart-beta
    title "3dneweraai/3d-new-era-ai 星数(近 22 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 296 --> 466
    line [310, 358, 379, 383, 388, 394, 400, 404, 415, 419, 420, 421, 425, 428, 430, 434, 436, 438, 448, 451, 452, 452]
```

2026-12-09 310 → 2027-01-02 452（+142）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `57e4b2e3cf6f` · [字段定义](../../DATASET.md)*
