# AmrDab/clawdcursor

⭐ 414 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/AmrDab/clawdcursor) · [官网](https://clawdcursor.com) · 个人维护

**MCP 服务器：让任意 AI agent 按名称操作桌面 GUI**

开源（MIT）的本地 MCP 服务器，向 Claude、Codex、Cursor 等任意 MCP 客户端暴露六个工具（accessibility/system/window/browser/computer/batch），用于操作 Windows、macOS 与 Linux 桌面。读取屏幕按四层顺序：浏览器页面、无障碍树、OCR、截图兜底，按元素名称执行动作并在每次操作后回报 confirmed/unverified/refused/failed 状态。自身无模型与 API key，决策由接入的 AI 完成；提供 Stop 按钮、暂停恢复与三种屏幕状态提示等安全机制。Realtime 子命令支持语音输入驱动本地 agent。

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

- 通过 MCP 协议向任意客户端提供六个桌面控制工具（默认 90 个细粒度工具，--compact 后 6 个）
- 四层感知顺序：页面/无障碍树/OCR/截图，按元素名称操作而非屏幕坐标
- 每次动作回报 confirmed/unverified/refused/failed，支持 expect 校验偏差
- Stop 按钮全进程停止、人机协作时自动等待空闲

## 适用场景

- 让 Claude Code 或 Codex 等 agent 代为完成只能通过 GUI 进行的操作
- 无 API/CLI 的桌面应用中自动化表单填写与点击
- 语音口述指令驱动本机 agent 执行任务

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L58: Clawd Cursor is a free, open-source (MIT) MCP server. Your AI (Claude, Codex, Cursor, a local model, any MCP client
> L64: Clawd Cursor is not an AI agent. It has no model and no API key of its own: your AI makes every decision, and Clawd
> L145: - **MCP** (Model Context Protocol): the standard way to plug tools into an AI app. Clawd Cursor is the tool side; 

## 星数曲线

```mermaid
xychart-beta
    title "AmrDab/clawdcursor 星数(近 9 点)"
    x-axis ["2026-11-30", "2026-12-05", "2026-12-09", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-25", "2026-12-28", "2026-12-29"]
    y-axis "stars" 406 --> 415
    line [409, 407, 408, 410, 411, 412, 413, 414, 414]
```

2026-11-30 409 → 2026-12-29 414（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `b24ce720a7eb` · [字段定义](../../DATASET.md)*
