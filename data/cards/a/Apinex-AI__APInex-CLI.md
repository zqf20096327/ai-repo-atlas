# Apinex-AI/APInex-CLI

⭐ 48 · JavaScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/Apinex-AI/APInex-CLI) · [官网](https://apinex.bond/cli) · 组织维护

**终端里的 AI 编程 agent：检查代码、编辑文件、运行测试**

面向终端的 AI 编程 agent，以 Node.js CLI 形式发布，提供全屏 TUI 与一次性文本两种模式：交互模式下可读取/搜索/写入/编辑文件、运行 shell 命令与网络工具；管道模式仅返回文本。通过浏览器 OAuth（PKCE）登录 APInex 账户，模型目录与计费来自 APInex 服务端。要求 Node.js 20+、联网，且权限守卫并非沙箱，README 明确提示对不可信项目使用一次性 checkout 或容器。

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

- 交互 TUI 与管道两种模式：多步任务可执行工具，管道仅返回文本
- 浏览器 OAuth (PKCE) 与 --device 设备码登录，无需手动复制 API key
- 读取 APINEX.md/.cursorrules/CLAUDE.md 等项目指令文件并逐级向上查找
- 支持会话保存/恢复、模型切换与 shell 补全脚本生成

## 适用场景

- 让 agent 检查仓库、识别测试命令并解释结构后再做编辑
- 通过管道把 diff 或错误日志送入获得审查与解释文本
- 用 git diff 生成 Conventional Commit 建议消息

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: **AI coding agent for your terminal.** Fix bugs, refactor code, and work with your repository in a full-screen termi
> L17: Works on macOS, Linux, and Windows. Requires **Node.js 20+, internet access, and an APInex account** with access to
> L50: |`apinex` in an interactive terminal|Multi-step coding tasks|The agent can read/search/write/edit files, run shell 

## 星数曲线

```mermaid
xychart-beta
    title "Apinex-AI/APInex-CLI 星数(近 7 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-04", "2026-12-10", "2026-12-14", "2026-12-24", "2026-12-26"]
    y-axis "stars" 41 --> 49
    line [42, 43, 45, 46, 47, 48, 48]
```

2026-11-30 42 → 2026-12-26 48（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `7c7109e81995` · [字段定义](../../DATASET.md)*
