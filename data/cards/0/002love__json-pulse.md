# 002love/json-pulse

⭐ 6 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/002love/json-pulse) · [官网](https://json.dentry.rocks) · 个人维护

**面向前端开发者的流式 JSON 实时检视 React 组件**

json-pulse 是一个 React 19 的 JSON 检视组件库：通过增量流式解析器实时渲染不完整/未闭合的 JSON 字符串，以类似 Chrome DevTools 的方式闪烁提示新增键与变更值，内置虚拟化支持 10 万+ 节点的渲染，并提供键盘导航、全树搜索、JSONPath 复制、Tailwind/shadcn 主题适配。另提供无 React 依赖的 headless core 包。安装方式为 npm/pnpm，MIT 许可，无运行时依赖。适用对象为构建 AI 工具调用、MCP 检视器、SSE 流与 API 调试界面的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 增量流式解析 partial JSON，自动剥离 LLM 的 ```json 代码围栏
- DevTools 风格 diff 闪烁（新增键绿色、变更值琥珀色）
- 零依赖虚拟化，支持 100k+ 节点渲染
- 提供 headless core 包（解析/diff/扁平化/搜索，无 React 依赖）

## 适用场景

- 调试 LLM 工具调用的流式 JSON 输出
- 检视 MCP inspector 或 SSE 接口的实时数据
- 在 eval 看板中展示大型 API 响应负载

## 场景标签

 · 领域:开发者工具/前端组件

## 证据(README 行号)

> L8: A modern, drop-in **React 19 alternative to `react-json-view`** built for AI tool-calls, MCP inspectors, SSE streams
> L12: - **Incremental Streaming JSON Parser:** pass raw partial/unclosed JSON (`partial={streamingString}`) — keys, strin

## 星数曲线

```mermaid
xychart-beta
    title "002love/json-pulse 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-18"]
    y-axis "stars" 2 --> 7
    line [3, 6, 6]
```

2026-12-14 3 → 2026-12-18 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `712156f6e332` · [字段定义](../../DATASET.md)*
