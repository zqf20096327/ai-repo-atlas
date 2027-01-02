# claude-dev-suite/claude-dev-suite

⭐ 55 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/claude-dev-suite/claude-dev-suite) · 组织维护

**为一个仓库自动配置七种 AI 编码助手的工具包**

指向一个仓库后，它检测技术栈并写入该技术栈所需的配置：专业 agents、框架技能知识库、MCP 服务器与路径作用域规则，一次安装可同时生成 Claude Code、GitHub Copilot、Cursor、Gemini CLI、Codex CLI、Cline 与 Kimi Code 七种助手的配置文件。核心机制是读取项目 manifests 自动探测栈、以 AGENTS.md 为跨助手主指令文件、secrets 本地加密存储且输出均可提交。桌面版需 Node.js 20+，安装器尚未代码签名。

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

- 读取 manifests 自动检测技术栈，无需问卷
- 一次安装生成七种 AI 编码助手的配置
- Secrets 本地存储（Windows DPAPI / 0600 文件）并注入 MCP 启动器
- 写出的配置无机器路径、无密钥明文，覆盖前自动备份

## 适用场景

- 新接手一个 monorepo，快速为团队统一配置各 AI 编码助手
- 让多项目复用同一套 agents、技能与 MCP 服务器目录
- 在团队仓库中提交共享的 AI 助手配置，成员克隆即用

## 场景标签

 · 领域:开发者工具/AI 编码助手配置

## 证据(README 行号)

> L9: **Point it at a repo and it configures your AI coding assistant for that stack** — specialized agents, framework ski
> L77: **Key Principle**: Dev-Suite is a **source repository** that initializes your projects. It lives alongside your pro
> L108: - **Node.js v20+** - Required to build MCP servers and run the dashboard

## 星数曲线

```mermaid
xychart-beta
    title "claude-dev-suite/claude-dev-suite 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-16", "2026-12-18", "2026-12-30", "2027-01-02"]
    y-axis "stars" 50 --> 56
    line [51, 52, 53, 54, 55, 55]
```

2026-12-04 51 → 2027-01-02 55（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `dcdf00502acc` · [字段定义](../../DATASET.md)*
