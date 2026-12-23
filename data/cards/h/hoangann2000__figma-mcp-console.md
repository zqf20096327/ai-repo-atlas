# hoangann2000/figma-mcp-console

⭐ 20 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/hoangann2000/figma-mcp-console) · [官网](https://www.npmjs.com/package/figma-mcp-console) · 个人维护

**让 AI 助手实时读写 Figma 的 MCP server，无需 API token**

一个通过 Figma 桌面插件与本地桥接通信的 MCP server：AI 客户端经标准 stdio 通道连接后，可读取 Figma 帧并生成代码与资源、根据需求描述在 Figma 中绘制界面并截图自检、绘制 11 种标注法的图表、把网页绘制为可编辑图层、双向同步设计 tokens、运行设计检查。默认只读，需在插件中解除。需要 Node.js 18+ 与 Figma Desktop 应用，经 npx 运行，面向使用 AI 编码工具的前端/设计协作开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Figma ↔ AI 双向操作：帧转代码、需求转设计、设计 tokens 与 CSS/JSON 互转
- 11 种图表类型（userflow/BPMN/ERD/sequence/C4 等）绘制为标准标注法的可编辑图层
- Web → Figma：绘制网页或录制浏览流程为带箭头串联的屏幕序列
- 默认只读，插件活动日志记录每条 AI 命令

## 适用场景

- 把 Figma 设计稿直接实现进项目并导出图标图片
- 用自然语言在 Figma 中画出页面草图并自动修正
- 把网页或用户流程录制为 Figma 屏幕流程图
- 在 Figma 变量与代码侧设计 tokens 之间同步

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: > **Let your AI assistant read and design in Figma — no API token, no rate limits.**
> L121: Standard MCP stdio transport — any client works. Set the command to `npx` with args `["-y", "figma-mcp-console@lat
> L24: You need Node.js 18+ and the **Figma Desktop** app (the web app cannot run development plugins).

## 星数曲线

```mermaid
xychart-beta
    title "hoangann2000/figma-mcp-console 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-12-02", "2026-12-18", "2026-12-19", "2026-12-23"]
    y-axis "stars" 13 --> 21
    line [14, 15, 18, 20, 20]
```

2026-11-24 14 → 2026-12-23 20（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `de0d507048b5` · [字段定义](../../DATASET.md)*
