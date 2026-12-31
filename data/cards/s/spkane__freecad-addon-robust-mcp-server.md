# spkane/freecad-addon-robust-mcp-server

⭐ 315 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/spkane/freecad-addon-robust-mcp-server) · [官网](https://spkane.github.io/freecad-addon-robust-mcp-server/) · 个人维护

**把 MCP 助手接入 FreeCAD 的服务器与 Bridge 工作台插件**

由两个组件构成：运行在 FreeCAD 内的 Robust MCP Bridge 工作台，以及由助手启动的独立 MCP Server，二者通过配对连接。默认提供 172 个工具加 5 个可选工具，支持参数化建模、文档检查、GUI 视图捕获、STEP/STL/3MF/OBJ/IGES 导入导出与 CAM 作业模拟，提供 GUI、headless、socket、XML-RPC、embedded 五种连接模式。要求 FreeCAD 1.0.2+ 与 Python 3.11+，bridge 仅监听 loopback 并需配对，README 明确说明配对无法阻止同账户下其他软件使用凭据。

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

- 默认 172 个工具、5 个可选工具，覆盖建模/检查/导入导出/CAM
- 支持 GUI、headless、socket、XML-RPC、embedded 五种连接模式
- bridge 仅监听 loopback，需配对后接受 Python 执行
- 提供 Docker 镜像（仅含 server 端）

## 适用场景

- 让 MCP 助手在 FreeCAD 中生成参数化零件和电子表格驱动模型
- 导入 STEP/STL 并导出多种 CAD 交换格式
- 在 CAM 中检查刀路并模拟材料去除

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L16: Connect an MCP assistant to FreeCAD
> L21: **Robust MCP Bridge** runs inside FreeCAD. Your assistant starts the separate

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `786853d0b6ea` · [字段定义](../../DATASET.md)*
