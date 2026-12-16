# DigitalDreams-Lab/OpenVorld

⭐ 41 · JavaScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/DigitalDreams-Lab/OpenVorld) · [官网](https://openvorld.com) · 组织维护

**开源 AI agent 编排台：以像素 RPG 世界可视化团队协作**

为 AI agent 提供可视化工作台的 harness：每个项目是一个 vorld，包含 crew（成员）、共享项目文件夹与 writ（访问审批）机制。成员可有各自角色、个性与不同模型后端，组队共享对话并用 @mentions 交接任务；支持语音输入指挥成员、审批文件夹/命令/站点访问请求，产出 XP/等级。数据以 YAML/JSON 本地存储，无托管后端；浏览器功能需 Chrome 或 Edge。基于 Node.js 20+，提供桌面安装包或浏览器运行方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- writ 审批机制：成员按需请求文件夹/命令/站点访问
- 每个成员可接不同后端：Claude Code、Codex、OpenAI 兼容 API（OpenRouter/Ollama/LM Studio）
- 本地优先：世界与历史存为本地 YAML/JSON，无账号无托管后端
- Packs 系统自定义模板、角色、主题与 provider 设置

## 适用场景

- 以村庄/办公室界面可视化管理软件项目中的多个 agent
- 让多个 agent 组队围绕目标协作并审批它们的访问请求
- 远程通过 SSH 隧道访问部署在 Linux 服务器上的本地引擎

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L6:  An open-source harness for your AI agents, shown as a living RPG world: your projects, your crew, and the work you 
> L55: Use installed agent tools such as **Claude Code** or **Codex**, or connect an **OpenAI-compatible API** such as Ope

## 星数曲线

```mermaid
xychart-beta
    title "DigitalDreams-Lab/OpenVorld 星数(近 13 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16"]
    y-axis "stars" 0 --> 44
    line [3, 7, 8, 20, 25, 29, 31, 32, 35, 36, 40, 41, 41]
```

2026-11-17 3 → 2026-12-16 41（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `2f4e401fe157` · [字段定义](../../DATASET.md)*
