# AmrDab/clawdcursor

⭐ 407 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/AmrDab/clawdcursor) · [官网](https://clawdcursor.com) · 个人维护

**MCP 服务器：让任意 AI agent 安全操控桌面 GUI**

开源 MIT 的本地 MCP 服务器，为 Claude、Codex、Cursor 或本地模型等任意 MCP 客户端提供六个工具（accessibility/system/window/browser/computer/batch），在 Windows、macOS、Linux 上读取屏幕并以元素名称执行点击、输入等操作。按页面直连（Playwright/CDP）、无障碍树、OCR、截图的顺序选择读取方式，每次操作后回读屏幕并报告 confirmed/unverified/refused/failed。自身不含模型、不需要 API key；支持多显示器，需用户一次性授权，无内置策略引擎，依赖应用暴露无障碍信息。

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

- 六个 MCP 工具按页面/无障碍树/OCR/截图四级顺序读取屏幕，按元素名称操作
- 每次操作回读屏幕并报告 confirmed/unverified/refused/failed，支持 expect 偏差检测
- Stop 按钮、暂停/恢复、屏幕状态提示、密码字段不读取等本机安全机制
- 本地运行仅绑定 127.0.0.1 且需 bearer token，屏幕文本以不可信数据标记传递

## 适用场景

- 让 AI agent 在无 API/CLI 的 GUI 应用中代为完成操作
- 自动化桌面流程时要求人工接管登录、2FA 等步骤
- 通过无障碍树按名称操作应用而非依赖截图坐标

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L26: Clawd Cursor is a free, open-source (MIT) MCP server. Your AI (Claude, Codex, Cursor, a local model, any MCP client
> L32: Clawd Cursor has no model and no API key of its own: your AI makes every decision. Use it for the steps that only e
> L113: - **MCP** (Model Context Protocol): the standard way to plug tools into an AI app. Clawd Cursor is the tool side; 

## 星数曲线

```mermaid
xychart-beta
    title "AmrDab/clawdcursor 星数(近 10 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-16", "2026-11-22", "2026-11-23", "2026-11-26", "2026-12-05", "2026-12-07"]
    y-axis "stars" 405 --> 410
    line [406, 407, 408, 407, 406, 407, 408, 409, 407, 407]
```

2026-11-07 406 → 2026-12-07 407（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `86152f894461` · [字段定义](../../DATASET.md)*
