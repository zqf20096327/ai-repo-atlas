# aks2002aks/openbim-editor

⭐ 9 · Rust · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/aks2002aks/openbim-editor) · 个人维护

**浏览器端开源 BIM 建模器，内置 MCP 服务器供 AI 客户端操作**

一个在浏览器中运行的 BIM 建筑建模程序，核心用 Rust 编译为 WebAssembly，界面为 TypeScript + Three.js，提供墙/门窗/楼板/屋顶/结构构件/机电系统等建模、.rvt 与 IFC 读取、IFC4/DXF/glTF/CSV 导出、自托管协作服务器。内置 Rust 编写的 MCP 服务器，提供 18 个工具，Claude、Gemini CLI、Cursor 等 MCP 客户端可通过它读取和修改模型，AI link 在编辑器中实时显示每次变更。运行需 Node.js 20+，文件在本地读写、不上传。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 MCP 服务器，18 个工具供任意 MCP 客户端读写模型
- 浏览器中读取 .rvt 与 IFC2x3/IFC4，导出 IFC4/DXF/glTF
- 核心为 Rust/WebAssembly，含平面框架求解器与 1000+ 族库
- 本地运行协作服务器，支持共享与元素借用式实时协作

## 适用场景

- 在浏览器中建模建筑并导出 IFC 交给 Revit 等程序
- 让 Claude 等 MCP 客户端根据文字描述逐步画出建筑模型
- 读取现有 Revit/IFC 文件做查看与局部修改
- 团队自托管协作服务器做模型共享与协同编辑

## 场景标签

 · 领域:建筑/工程/BIM 工具

## 证据(README 行号)

> L7:  The open-source BIM editor with an AI door built in.
> L46: OpenBIM Editor is an original building-modelling program for the web. It aims to cover what architects and engineer
> L67: |AI (MCP server)|18 tools for any MCP client to read and change a project, with a live link that shows each change 

## 星数曲线

```mermaid
xychart-beta
    title "aks2002aks/openbim-editor 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 6 --> 9
    line [7, 8, 8]
```

2026-12-30 7 → 2027-01-02 8（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `c4f58ab4d2d8` · [字段定义](../../DATASET.md)*
