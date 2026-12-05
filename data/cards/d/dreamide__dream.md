# dreamide/dream

⭐ 50 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/dreamide/dream) · [官网](https://dreamide.dev) · 组织维护

**管理多个 AI 编码 agent 的桌面 IDE**

Dream 是一个 Electron 桌面 IDE，用于同时使用多个 AI 编码 agent CLI：提供多项目工作区、并排多聊天视图、Git 工作流、文件浏览与 diff 渲染、集成终端、浏览器预览面板，以及 SSH 远程主机与 dream-host 后台运行支持。通过 composer 中输入 $ 发现并加载各 CLI 的 Agent Skills（按各家 CLI 自身的发现方式读取 Claude Code/Codex/OpenCode/Cursor 技能目录）。运行前提是至少安装一个受支持的 agent CLI；源码用 pnpm 开发构建，另提供各平台安装包与自动更新。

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

- 多项目工作区与多聊天同时查看
- Agent Skills 发现、切换与脚手架管理（Settings > Skills）
- SSH/配对主机与 dream-host 使 agent 在无桌面应用时持续运行
- macOS/Windows/Linux 安装包，electron-updater 自动更新

## 适用场景

- 在多个 AI 编码 agent 间切换协作开发
- 同时在多个项目上运行 AI 编码会话
- 通过远程主机让 agent 长时间运行任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Dream is a desktop IDE for working with multiple AI coding agents.
> L22: At least one supported agent CLI:

## 星数曲线

```mermaid
xychart-beta
    title "dreamide/dream 星数(近 7 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-22", "2026-11-26", "2026-12-03", "2026-12-05"]
    y-axis "stars" 45 --> 51
    line [47, 46, 47, 48, 49, 50, 50]
```

2026-11-02 47 → 2026-12-05 50（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `7d369aff3c46` · [字段定义](../../DATASET.md)*
