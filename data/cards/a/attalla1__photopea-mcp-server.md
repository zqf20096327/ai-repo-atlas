# attalla1/photopea-mcp-server

⭐ 57 · TypeScript · MIT · 推送 2026-11-03 · [GitHub](https://github.com/attalla1/photopea-mcp-server) · 个人维护

**让 AI agent 通过 MCP 驱动 Photopea 进行图像编辑的服务器**

基于 TypeScript 的 MCP 服务器，将 agent 的编辑指令翻译为 Photopea JavaScript API 调用，经 stdio 与 WebSocket 桥接在浏览器中执行。注册 46 个工具，覆盖文档创建、图层、文字/形状、滤镜调整、选区、导出与批处理；首次调用自动打开浏览器加载 Photopea。要求 Node.js >= 18 与现代浏览器；浏览器页面刷新会丢弃未保存内容，重脚本可能造成 UI 无响应。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 46 个 MCP 工具覆盖文档、图层、文字形状、图像效果与导出工具链
- 通过 stdio + WebSocket 桥接将 agent 指令转为 Photopea JavaScript API 调用
- 支持 PNG/JPG/WebP/PSD/SVG 导出与批量处理
- 浏览器桥接仅绑定 127.0.0.1，run_script 工具标注 destructive 供客户端审批

## 适用场景

- 用对话指令生成海报并导出 PNG
- 批量调整照片亮度/饱和度并转换格式
- 将产品图填入 PSD 模板占位图层并导出

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L25:     A[Agent] <-->|stdio| B[MCP Server]
> L30: Your agent sends editing commands through the MCP protocol. The server translates these into Photopea JavaScript AP
> L220: **MCP Server** (`src/server.ts`) -- Registers all 46 tools with the MCP SDK and connects via stdio transport.

## 星数曲线

```mermaid
xychart-beta
    title "attalla1/photopea-mcp-server 星数(近 12 点)"
    x-axis ["2026-10-28", "2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-22", "2026-11-27", "2026-11-30"]
    y-axis "stars" 43 --> 58
    line [46, 47, 48, 44, 50, 51, 53, 54, 55, 56, 57, 57]
```

2026-10-28 46 → 2026-11-30 57（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `610346e639a5` · [字段定义](../../DATASET.md)*
