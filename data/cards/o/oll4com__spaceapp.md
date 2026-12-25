# oll4com/spaceapp

⭐ 27 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/oll4com/spaceapp) · [官网](https://spaceapp.dev) · 组织维护

**自托管工作区：并排持久运行多个 AI 编码 CLI**

基于 Docker Compose 的自托管 Web 应用，把多个终端窗口替换为房间与面板：每个面板是一个 AI 编码 CLI、copilot、浏览器或工具，会话持久保留。内置 Nous 代理读取各面板进度并按 /goal 推进任务，另提供 6 个 copilot 与 3 个 studio 模块。CLI 使用用户自己的账号或 API key 登录，凭据存放在核心不挂载的容器卷中；各面板共享记忆与技能。提供 npm 启动器、备份/回滚、凭据管理等日常命令，房间声明不是安全边界。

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

- 每房间最多运行 16 个 AI 编码助手/终端/工具，会话持久
- Nous 代理读取面板进度并执行 /goal，敏感操作前询问
- CLI 以用户自己的账号/API key 登录，凭据隔离存放
- small/medium/large 三档 Docker Compose profile

## 适用场景

- 在自托管服务器上让多个编码代理关闭电脑后继续工作
- 把散落的 AI CLI 终端集中到带记忆的房间中管理
- 给代理布置过夜目标，次日查看 Goals 标签的结果

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L13: SpaceApp is a web app you run on your own machine with Docker. It replaces a wall of terminal windows with **rooms*
> L15:  Run OpenCode , OpenAI Codex , Claude Code , Google Gemini , Qwen , Kimi , Grok , and DeepSeek concurrently in pers
> L31:  🤖 15 AI coding CLIs Run up to 16 AI coding assistants, terminals and tools per room. Rooms stay warm, so their ses

## 星数曲线

```mermaid
xychart-beta
    title "oll4com/spaceapp 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-13", "2026-12-16", "2026-12-25"]
    y-axis "stars" 26 --> 32
    line [30, 31, 27, 27]
```

2026-11-26 30 → 2026-12-25 27（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `2755bea3fad9` · [字段定义](../../DATASET.md)*
