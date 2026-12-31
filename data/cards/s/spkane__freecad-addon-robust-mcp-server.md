# spkane/freecad-addon-robust-mcp-server

⭐ 315 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/spkane/freecad-addon-robust-mcp-server) · [官网](https://spkane.github.io/freecad-addon-robust-mcp-server/) · 个人维护

**让 MCP 助手操作 FreeCAD 建模、检查与导出的服务器**

由两个组件构成：运行在 FreeCAD 内的 Robust MCP Bridge 工作台插件，与助手启动的独立 Robust MCP Server，经 stdio/loopback 配对通信。默认提供 175 个工具（含 5 个可选），支持构建 Part 实体、PartDesign 特征、约束草图与表格驱动模型，检查与验证文档、捕获 GUI 视图，导入 STEP/STL，导出 STEP/STL/3MF/OBJ/IGES，并创建 CAM 任务与模拟材料去除。要求 FreeCAD 1.0.2+ 与 Python 3.11+，配对后客户端可以当前用户权限执行 Python，需注意安全边界。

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

- 默认 175 个工具覆盖建模、检查、导入导出与 CAM
- 支持 GUI、headless、socket、XML-RPC、embedded 五种连接模式
- bridge 监听 loopback 并需配对后才接受 Python 执行
- 提供 PyPI 包与仅含 server 的 Docker 镜像

## 适用场景

- 让 MCP 助手在 FreeCAD 中构建参数化零件并诊断建模错误
- 检查现有 FreeCAD 文档并准备 STEP/STL 等格式导出
- 创建 CAM 任务并模拟材料去除

## 场景标签

 · 领域:CAD/3D 建模工具

## 证据(README 行号)

> L16: Connect an MCP assistant to FreeCAD
> L21: **Robust MCP Bridge** runs inside FreeCAD. Your assistant starts the separate
> L56: The tool reference lists **175 tools by default**

## 星数曲线

```mermaid
xychart-beta
    title "spkane/freecad-addon-robust-mcp-server 星数(近 19 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 278 --> 318
    line [281, 282, 283, 284, 286, 289, 291, 292, 297, 300, 302, 304, 305, 306, 308, 309, 313, 314, 315]
```

2026-12-02 281 → 2026-12-31 315（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e303f87dad01` · [字段定义](../../DATASET.md)*
