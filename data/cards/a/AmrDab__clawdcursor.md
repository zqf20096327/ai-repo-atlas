# AmrDab/clawdcursor

⭐ 413 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/AmrDab/clawdcursor) · [官网](https://clawdcursor.com) · 个人维护

**让 AI agent 在桌面 GUI 上安全操作的本地 MCP 服务器**

以 MCP 服务器形式运行（npm 包、Node 20+），本机不内置模型与 API key，由接入的 AI 客户端（Claude、Codex、Cursor、本地模型等）做决策，clawdcursor 执行并核验。按页面直连（Playwright）、accessibility tree、OCR、截图的顺序读取屏幕，按元素名操作，每次动作返回 confirmed/unverified/refused/failed 状态。支持多显示器、人机协作暂停卡、密码字段不回读、危险快捷键屏蔽与本地 token 绑定。依赖应用暴露 accessibility 信息；Linux 支持 X11 且未被基准测试覆盖。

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

- 六类工具：accessibility/system/window/browser/computer/batch，--compact 模式合并为 6 个，默认 90 个
- 按名操作元素，截图作为最后手段，每次动作回读核验
- Stop 按钮、暂停恢复、空闲检测让出鼠标键盘等安全机制
- realtime 模式：本地语音转文字驱动桌面操作，约 488 MB 一次性下载

## 适用场景

- 让 AI agent 完成 GUI 独有的桌面操作步骤
- 在无 API/CLI 的应用中自动化流程
- 需要人在环节中处理登录、2FA 后任务继续接力

## 场景标签

`浏览器自动化` `GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L35: Clawd Cursor is a free, open-source (MIT) MCP server. Your AI (Claude, Codex, Cursor, a local model, any MCP client
> L41: Clawd Cursor is not an AI agent. It has no model and no API key of its own: your AI makes every decision, and Clawd
> L122: - **MCP** (Model Context Protocol): the standard way to plug tools into an AI app. Clawd Cursor is the tool side; 

## 星数曲线

```mermaid
xychart-beta
    title "AmrDab/clawdcursor 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-05", "2026-12-09", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-24"]
    y-axis "stars" 406 --> 413
    line [408, 409, 407, 408, 410, 411, 412, 412]
```

2026-11-25 408 → 2026-12-24 412（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `4864270b97fa` · [字段定义](../../DATASET.md)*
