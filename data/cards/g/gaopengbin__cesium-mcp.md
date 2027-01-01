# gaopengbin/cesium-mcp

⭐ 158 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/gaopengbin/cesium-mcp) · [官网](https://gaopengbin.github.io/cesium-mcp/) · 个人维护 · 中文 README

**让 AI agent 通过 MCP/函数调用控制 CesiumJS 三维地图的运行时**

以 cesium-mcp-bridge 为协议无关的 CesiumJS 命令执行核心（60+ 命令），通过四种集成路径暴露给 AI 驱动：浏览器内 agent、WebMCP 页面本地工具、Web 应用内 function calling、MCP runtime（stdio/HTTP）。工具按 14 个 toolset 组织（88 个命令工具），覆盖视角控制、实体/图层操作、BIM 查询、热力图等；支持环境变量切换语言与 toolset。普通 MCP 用户只需 npx 运行 runtime 包即可连接 Claude Desktop、Cursor、Dify 等宿主。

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

- 协议无关 bridge 核心，四种集成路径复用同一命令层
- 88 个命令工具、14 个 toolset，支持运行时动态激活
- WebMCP 模式经 document.modelContext 暴露 87 个浏览器安全命令，零后端
- MCP runtime 支持 stdio/HTTP 双传输，通过官方 server-stateless 一致性场景 28/28

## 适用场景

- 在 Claude Desktop / Cursor / Dify 中对话式操作三维地图场景
- 在自有 Web 应用中嵌入 AI 助手控制 CesiumJS Viewer
- 让浏览器内 agent 直接发现并调用页面本地地图工具
- 为编码助手提供 CesiumJS API 知识库

## 场景标签

`浏览器自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L14:  cesium-mcp-bridge is the protocol-agnostic Cesium command executor. Separate adapters expose it to browser-only ag
> L97: The bridge remains the execution core, while contracts and protocol adapters stay separate. Pick whichever driver m
> L166: ### Path 3 — Use from Claude Desktop / Cursor / Dify (MCP)

## 星数曲线

```mermaid
xychart-beta
    title "gaopengbin/cesium-mcp 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-09", "2026-12-24", "2026-12-30", "2027-01-01"]
    y-axis "stars" 153 --> 159
    line [154, 155, 156, 157, 158, 158]
```

2026-12-03 154 → 2027-01-01 158（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `e207bcf8459a` · [字段定义](../../DATASET.md)*
