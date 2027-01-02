# spkane/freecad-addon-robust-mcp-server

⭐ 315 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/spkane/freecad-addon-robust-mcp-server) · [官网](https://spkane.github.io/freecad-addon-robust-mcp-server/) · 个人维护

**把 MCP 助手接入 FreeCAD，实现参数化建模与导出**

由两部分组成：运行在 FreeCAD 内的 Robust MCP Bridge 工作台插件，以及由助手启动的独立 Robust MCP Server，二者配对后使 MCP 助手可构建参数化零件、检查现有文档并准备导出。默认提供 176 个工具和 5 个可选工具，支持 GUI、headless、socket、XML-RPC、embedded 五种连接模式，可导入 STEP/STL，导出 STEP、STL、3MF、OBJ、IGES，并可创建 CAM 作业与模拟材料去除。桥接仅监听 loopback 并要求配对；配套镜像仅含服务器端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 默认 176 个工具加 5 个可选工具，覆盖建模、检查与导出
- 支持 GUI、headless、socket、XML-RPC、embedded 五种连接模式
- 桥接监听 loopback 并要求配对后才能执行 Python
- 提供 Docker 镜像（仅含 server 部分）

## 适用场景

- 让 MCP 助手在 FreeCAD 中构建参数化零件与草图
- 检查现有 FreeCAD 文档并诊断建模错误
- 将模型导入 STEP/STL 并导出多种 CAD 格式
- 创建 CAM 作业并模拟材料去除

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L16: Connect an MCP assistant to FreeCAD
> L21: **Robust MCP Bridge** runs inside FreeCAD. Your assistant starts the separate
> L56: The tool reference lists **176 tools by default**

## 星数曲线

```mermaid
xychart-beta
    title "spkane/freecad-addon-robust-mcp-server 星数(近 19 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 279 --> 318
    line [282, 283, 284, 286, 289, 291, 292, 297, 300, 302, 304, 305, 306, 308, 309, 313, 314, 315, 315]
```

2026-12-04 282 → 2027-01-02 315（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `ae1d7d361291` · [字段定义](../../DATASET.md)*
