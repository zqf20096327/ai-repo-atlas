# dwnmf/KOMPAS-3D-MCP-bin

⭐ 51 · Python · 推送 2026-11-25 · [GitHub](https://github.com/dwnmf/KOMPAS-3D-MCP-bin) · 个人维护

**通过 MCP 将 KOMPAS-3D 接入 AI 客户端的 Windows 工具**

预编译的 Windows MCP 代理（kompas-mcp.exe），在本机将 КОМПАС-3D CAD 软件接入 Codex、Claude Desktop、Roo Code、Cline 等 MCP 客户端。AI 客户端可生成 2D 图纸、创建/修改 3D 零件、检查模型结构、截图并导出 DXF/JSON。AI 不直接访问 COM API，命令经过安全代理层；提供 runtime memory 存放大型结果以压缩回复。使用前需在 kompasmcp.ru 获取 config.json 激活，且要求本机已安装 КОМПАС-3D。随附 Codex skill 改善工作流理解。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预编译 Windows exe，无需自行构建
- 2D 图纸与 3D 零件建模（草图/拉伸/旋转/sweep/loft/阵列等）
- 模型检查、截图验证与 DXF/JSON 导出
- AI 命令经安全代理层，不直接暴露 COM API

## 适用场景

- 用自然语言让 AI 客户端生成 2D 工程图
- 对话式创建和修改 3D 零件并截图验证
- 通过 CAD-as-Code 脚本自动化重复建模流程

## 场景标签

 · 领域:工程/CAD 自动化

## 证据(README 行号)

> L3: KOMPAS-3D MCP подключает КОМПАС-3D к AI-клиентам через MCP. Можно просить Codex, Claude, Roo Code, Cline и другие MC
> L24: - MCP-клиент: Codex, Claude Desktop, Roo Code, Cline или другой клиент с поддержкой запуска локальной команды.

## 星数曲线

```mermaid
xychart-beta
    title "dwnmf/KOMPAS-3D-MCP-bin 星数(近 10 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-19", "2026-11-28", "2026-12-04", "2026-12-05"]
    y-axis "stars" 38 --> 52
    line [40, 39, 42, 44, 46, 47, 48, 50, 51, 51]
```

2026-11-02 40 → 2026-12-05 51（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `8e42673d251d` · [字段定义](../../DATASET.md)*
