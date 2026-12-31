# umami-software/dream

⭐ 51 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/umami-software/dream) · [官网](https://dream.umami.is) · 组织维护

**面向使用多个 AI 编码代理的开发者的桌面 IDE**

Electron 桌面应用，为同时运行多个 AI 编码代理 CLI 提供统一工作界面：多项目标签工作区、多聊天窗口、Git 状态/分支/提交/PR 流程、文件浏览器与 diff 渲染、集成终端、浏览器预览面板。通过 Hub 支持桌面间 HTTPS 配对延续会话；提供独立 Host（带 Hub API 与 MCP）供独立应用调用；在输入框中键入 `$` 可为所选代理加载技能，并按各 CLI 的目录约定发现 Claude Code、Codex、OpenCode、Antigravity 技能文件夹。要求至少安装一个受支持的代理 CLI。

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

- 多聊天同屏与多项目标签工作区
- Hub 桌面间 HTTPS 配对，延续同一会话与运行
- 独立 Host 提供作用域化 Hub API 与 MCP
- 跨多种代理 CLI 的 Agent Skills 发现与脚手架管理

## 适用场景

- 在同一桌面应用中并行管理多个 AI 编码代理会话
- 在另一台电脑上通过 HTTPS 接续未完成的代理任务
- 在设置中统一浏览、启停和创建代理技能文件夹

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Dream is a desktop IDE for working with multiple AI coding agents.
> L24: At least one supported agent CLI:

## 星数曲线

```mermaid
xychart-beta
    title "umami-software/dream 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 50 --> 52
    line [51, 51]
```

2026-12-30 51 → 2026-12-31 51（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `94552dc96573` · [字段定义](../../DATASET.md)*
