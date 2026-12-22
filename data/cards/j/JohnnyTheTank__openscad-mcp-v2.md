# JohnnyTheTank/openscad-mcp-v2

⭐ 6 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/JohnnyTheTank/openscad-mcp-v2) · [官网](https://www.npmjs.com/package/openscad-mcp-v2) · 个人维护

**面向 3D 打印用户的 MCP 服务器：AI 写参数化 OpenSCAD 并导出 3MF**

本地运行的 OpenSCAD MCP 服务器：用户在支持 MCP 的客户端中描述零件，客户端的模型编写参数化 OpenSCAD 代码，服务器负责用 OpenSCAD 检查代码、渲染图像供模型自查、在 OpenSCAD 窗口实时显示、保留版本历史并导出 3MF/STL。服务器本身不调用语言模型、不需要 API key，推理由客户端的模型完成。要求安装 OpenSCAD 开发快照版（2024 或更新），其他客户端还需 Node.js 22+。不适用于有机/雕塑类形状。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 客户端 AI 写参数化 OpenSCAD 代码，服务器检查、渲染并导出 3MF/STL
- 渲染图像回传给模型自查，measure_design 读取壁厚、孔径等尺寸
- open_in_openscad 实时同步，链接已有 .scad 文件原地编辑
- 内置 Bambu Lab、Prusa、Creality 打印机 build volume 适配与 FDM 设计准则

## 适用场景

- 给 3D 打印机做实用的结构件：支架、卡扣、盒子、替换旋钮
- 用自然语言迭代修改已有 .scad 文件的参数
- 打印前通过渲染图和实尺寸检查确认零件符合预期

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L19: A local MCP server for OpenSCAD. You describe a part in your MCP client and its AI writes the OpenSCAD code. This s
> L27: - You already use an **AI assistant with MCP support** (list above, setup). The server calls no language model and 

## 星数曲线

```mermaid
xychart-beta
    title "JohnnyTheTank/openscad-mcp-v2 星数(近 5 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-22"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-09 3 → 2026-12-22 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `a90b88f60146` · [字段定义](../../DATASET.md)*
