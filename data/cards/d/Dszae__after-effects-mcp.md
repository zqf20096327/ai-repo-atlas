# Dszae/after-effects-mcp

⭐ 4 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Dszae/after-effects-mcp) · 个人维护

**让 AI 客户端与面板驱动 After Effects 创建动画的 MCP server**

一个 MCP server 加 AE 内嵌面板：通过 33 个工具让 Claude/Cursor 等 AI 客户端操作 Adobe After Effects——项目与合成管理、创建文本/形状/相机等图层、打关键帧、写表达式、加效果，并可用 aerender 后台渲染或导出帧回传给模型查看。安全机制包括每步可撤销、拒绝在有未保存修改时新建/打开项目、命令超时取消。要求 After Effects 2024（macOS 支持未验证）与 Node.js 18+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 33 个 MCP 工具覆盖图层/关键帧/表达式/效果/渲染
- AE Agent 面板可用 Claude/Codex/Antigravity 订阅登录，无需 API key
- 每个工具调用是一个 undo 步骤，支持参考图片输入
- 支持 mock 模式在内存中模拟 AE 用于测试

## 适用场景

- 用自然语言在 After Effects 里生成标题动画与动态图形
- 贴参考图让 AI 在合成中复刻风格
- 批量操作图层与渲染队列

## 场景标签

`视频生成` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Let AI assistants (Claude, Cursor, Antigravity, or any MCP client) drive **Adobe After Effects**: build compositions
> L65: The server speaks MCP over stdio. Point your client at `dist/index.js`. On Windows, forward slashes in paths avoid 
> L100: ## Tools (33)

## 星数曲线

```mermaid
xychart-beta
    title "Dszae/after-effects-mcp 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-27", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-26 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `51ca97e66857` · [字段定义](../../DATASET.md)*
