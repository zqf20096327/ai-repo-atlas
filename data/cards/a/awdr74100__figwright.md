# awdr74100/figwright

⭐ 1,689 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/awdr74100/figwright) · 个人维护

**双向 Figma MCP 服务器：让编码代理读取设计生成代码、回写画布**

Figwright 通过本地 WebSocket 中继连接 MCP 服务器与 Figma 插件，使 Claude Code、Cursor、Codex 等 MCP 客户端能与 Figma 双向交互：读取方向将选中设计转为感知框架的代码，复用现有组件与设计令牌；写入方向提供 147 个工具直接创建编辑画布元素。全部在本机运行，支持 Figma 免费版，通过 npx 启动服务器并从 GitHub Release 导入插件，多个代理可各占一个文件并行工作。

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

- 双向读写：147 个 MCP 工具覆盖读取与编辑画布
- 检测项目实际技术栈并复用现有组件、令牌与图标
- 本地 WebSocket 中继，设计数据不外发
- 以可安装 skills 封装读写工作流

## 适用场景

- 把 Figma 设计稿直接生成匹配现有代码库的组件代码
- 用编码代理在 Figma 画布上从需求描述搭建页面
- 多个代理同时在不同 Figma 文件上协作

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L17: Figwright connects an **MCP server** to a **Figma plugin** over a local WebSocket relay, so an AI agent (Claude Cod
> L34: - **Bidirectional**: not read-only. **147 tools** span reading _and_ writing the canvas, so an agent can both imple
> L149: Your MCP client launches the `@figwright/mcp` server and talks to it over stdio. The server relays each tool call 

## 星数曲线

```mermaid
xychart-beta
    title "awdr74100/figwright 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 1365 --> 1718
    line [1394, 1400, 1408, 1411, 1430, 1441, 1452, 1467, 1472, 1485, 1497, 1511, 1553, 1564, 1582, 1586, 1595, 1608, 1621, 1638, 1653, 1657, 1663, 1670, 1689, 1689]
```

2026-11-12 1,394 → 2026-12-11 1,689（+295）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `8babc7640ed0` · [字段定义](../../DATASET.md)*
