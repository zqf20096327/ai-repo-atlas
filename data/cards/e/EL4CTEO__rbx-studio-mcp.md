# EL4CTEO/rbx-studio-mcp

⭐ 34 · Luau · MIT · 推送 2026-12-28 · [GitHub](https://github.com/EL4CTEO/rbx-studio-mcp) · [官网](https://www.npmjs.com/package/@el4cteo/rbx-studio-mcp) · 个人维护

**让 AI agent 操作 Roblox Studio 的开源 MCP 服务器**

MCP 服务器加 Studio 插件，使 AI agent 可读取场景、编辑脚本、构建、试玩、截图，共 35 个工具；写操作经脚本编辑器通道执行且支持批量原子提交与撤销，属性名经引擎校验。带 Studio 内控制台面板，可运行 PATH 上的 31 种编码 agent；支持脚本目录双向 sync（含 luau-lsp 推送检查）与可选 Roblox Open Cloud 调用（需 API key）。通过 npm 安装，支持 Windows 与 macOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 35 个工具覆盖会话、脚本、实例、地形、试玩调试与截图
- 脚本写入经编辑器通道，保留未保存工作并拒绝过期编辑
- sync 双向同步脚本目录，推送经 luau-lsp 语法/类型检查
- Studio 面板可运行 31 种编码 agent（Claude Code、Codex、Gemini 等）

## 适用场景

- 用 Claude Code 或 Cursor 等 agent 直接搭建和修改 Roblox 场景
- 让 agent 在文件系统编辑脚本后同步到 Studio 试玩验证
- 通过 Open Cloud 管理 live 游戏的 datastore、资产上传与服务器运维

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: Free, open-source MCP server that lets an AI agent drive Roblox Studio: read your place, edit scripts, build, playte
> L28: claude mcp add rbx-studio -- npx -y @el4cteo/rbx-studio-mcp

## 星数曲线

```mermaid
xychart-beta
    title "EL4CTEO/rbx-studio-mcp 星数(近 15 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 22 --> 35
    line [23, 24, 25, 26, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 34]
```

2026-12-04 23 → 2027-01-02 34（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `27029730610a` · [字段定义](../../DATASET.md)*
