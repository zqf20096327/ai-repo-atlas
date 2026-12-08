# TimMikeladze/devbar

⭐ 33 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/TimMikeladze/devbar) · [官网](https://devbar.sh) · 个人维护

**网站内嵌标注工具栏：采集 UI 信息生成 agent 可用的提示词**

以 React 组件、CDN 脚本或 Chrome 扩展形式嵌入任意网站的调试工具栏，提供 Select/Marker/Draw/Capture/Record 五种标注工具，采集元素选择器、计算样式、React 组件树与截图并导出为单个 prompt。通过本地 CLI（bunx devbar.sh）将报告推送给项目内运行的 agent CLI（claude/codex/opencode），或经 MCP 供已开启的 agent 会话拉取；另提供 Workspace 路由查看运行状态、模型与费用。标注捕获仅在 localhost 页面探测，分发保持在 loopback。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Select 工具捕获元素选择器、React 组件路径与诊断信息，支持键盘在父子/兄弟节点间切换
- 标注与任务说明合并导出为 agent-ready prompt，截图以文件形式供 agent 读取
- 内置 stdio MCP 服务器（自实现，不依赖 MCP SDK），供已有 agent 会话拉取报告并检查/截图页面
- Agent tab 展示运行队列、所用模型、费用与 agent 的完整 prompt 与输出

## 适用场景

- 前端评审时标注 UI 问题并一键派发给本地编码 agent 修改
- 让已开启的 agent 会话通过 MCP 检查和截图当前浏览的页面
- 导出带选择器与组件树的结构化 bug 报告

## 场景标签

 · 领域:开发者工具/前端调试与 agent 工作流

## 证据(README 行号)

> L103: - **Push** — the report is handed to an agent CLI (`claude`, `codex`, or
> L111: claude mcp add devbar -- bunx devbar.sh mcp
> L117: |`devbar mcp`|MCP server on stdio|

## 星数曲线

```mermaid
xychart-beta
    title "TimMikeladze/devbar 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-12-08"]
    y-axis "stars" 31 --> 34
    line [32, 33, 33]
```

2026-11-08 32 → 2026-12-08 33（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `d5d019733d41` · [字段定义](../../DATASET.md)*
