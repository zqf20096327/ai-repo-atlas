# dreamide/dream

⭐ 51 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/dreamide/dream) · [官网](https://dreamdream.ai) · 个人维护

**桌面 IDE：统一管理多个 AI 编码代理 CLI**

基于 Electron 的桌面 IDE，用于同时操作多个 AI 编码代理。要求本机至少安装一个受支持的代理 CLI（Codex、Claude Code、OpenCode、Grok Build、Google Antigravity），IDE 提供多项目工作区、多会话并行聊天、Git 工作流、文件浏览器与 diff 渲染、集成终端、浏览器预览面板，以及 SSH 远程主机与 dream-host 后台运行能力；技能系统按各 CLI 原生方式发现技能目录，可在设置中浏览与生成技能。macOS/Windows/Linux 提供安装包，源码需 pnpm 构建。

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

- 多项目工作区与多个代理聊天会话并排查看
- Agent Skills：$ 符号调用，按各 CLI 原生方式发现 Claude Code/Codex/OpenCode/Antigravity 技能目录
- SSH/配对主机与 dream-host 让代理在无桌面应用时继续运行
- electron-builder 打包并支持 GitHub Releases 自动更新

## 适用场景

- 在同一个界面里并行使用多个 AI 编码代理
- 远程机器上保持代理运行并跨设备接入
- 集中管理多个项目的代理会话与 Git 工作流

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Dream is a desktop IDE for working with multiple AI coding agents.
> L22: At least one supported agent CLI:

## 星数曲线

```mermaid
xychart-beta
    title "dreamide/dream 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-22", "2026-11-26", "2026-12-03", "2026-12-06", "2026-12-07"]
    y-axis "stars" 45 --> 52
    line [46, 47, 48, 49, 50, 51, 51]
```

2026-11-07 46 → 2026-12-07 51（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `2ee7b65ef125` · [字段定义](../../DATASET.md)*
