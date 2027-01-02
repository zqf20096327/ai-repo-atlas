# spkane/freecad-addon-robust-mcp-server

⭐ 317 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/spkane/freecad-addon-robust-mcp-server) · [官网](https://spkane.github.io/freecad-addon-robust-mcp-server/) · 个人维护

**将 MCP 助手接入 FreeCAD 构建参数化模型的服务器与桥接插件**

由两个组件构成：运行在 FreeCAD 内的 Robust MCP Bridge 工作台插件，以及独立的 Robust MCP Server（经 PyPI 分发）。两者配对后，MCP 客户端可在用户权限下执行 Python，实现参数化建模、文档检查、STEP/STL/3MF/OBJ/IGES 导入导出与 CAM 作业仿真，默认提供 176 个工具及 5 个可选工具。支持 GUI、headless、socket、XML-RPC、embedded 五种连接模式；桥接仅监听回环地址并需配对认证，Docker 镜像仅含服务器端。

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

- 默认 176 个工具加 5 个可选工具，覆盖建模、检查、导入导出与 CAM
- 五种连接模式：GUI、headless、socket、XML-RPC、embedded
- 桥接监听 loopback 并要求配对认证，FreeCAD 侧可审查文件操作
- 提供 PyPI 包与仅含服务器端的 Docker 镜像

## 适用场景

- 让 MCP 助手在 FreeCAD 中构建参数化零件与约束草图
- 检查现有 FreeCAD 文档、验证模型并准备多格式导出
- 创建 CAM 作业并做材料去除的近似仿真

## 场景标签

 · 领域:CAD/工程设计与 AI 工具集成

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `96b2848dc9df` · [字段定义](../../DATASET.md)*
