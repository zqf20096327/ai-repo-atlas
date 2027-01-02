# nanbo0ne/O.R.C.A-for-Windows

⭐ 13 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/nanbo0ne/O.R.C.A-for-Windows) · [官网](https://orca-agent.io) · 个人维护 · 中文 README

**给 Windows 用户的本地 AI 工作区：对话、编程、自动化合一**

用 Go + Wails 构建的跨平台桌面应用（MIT），把模型对话、助手、编程模式、文件/图片处理、MCP、Skill、机器人和自动化放在同一可暂停可恢复的界面里。提供 ORCA Agent / 助手 / 编程三种模式，内置 Shell、Git、LSP、CodeGraph 等工具与权限策略，默认接入 DeepSeek，也支持自定义 OpenAI/Anthropic-compatible 端点。注意：本版本托管 llama.cpp 本地 AI 与 Computer Use 功能在所有平台暂时禁用，仅保留外部 OpenAI-compatible 本地服务配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种工作模式（ORCA Agent / 助手 / 编程），模式间保留历史并重建提示词与工具边界
- 工具覆盖文件、Shell、Git、LSP、CodeGraph、MCP（stdio/HTTP）、SKILL.md 发现
- 支持 DeepSeek 与自定义 OpenAI/Anthropic-compatible 端点，凭据本地保存
- 产物工具面向 DOCX/XLSX/PPTX/PDF，带结构化 sidecar 与校验

## 适用场景

- 在桌面端一站完成问答、调研、写作与办公文件处理
- 用编程模式做仓库开发、调试、重构与代码审查
- 通过机器人渠道（QQ/微信/飞书）接入长期自动化任务
- 配置外部 OpenAI-compatible 本地服务进行本地推理

## 场景标签

`编码 Agent` `代码审查` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L5: **O.R.C.A.**（**Open Reasoning & Computing Agent**）是面向真实工作的开源 AI 工作区：把模型对话、助手、编程、研究、文件与图片、工程工具、记忆和自动化放在同一个可暂停、可检查、可恢复
> L39: |**ORCA Agent**|跨会话协调、机器人渠道、长期入口|处理会话派发、等待和自动化；不是普通文本子代理的替代品|
> L49: - 首次启动只需输入并验证 DeepSeek Key，也可以跳过。新安装默认使用 `deepseek/deepseek-flash`（DeepSeek V4.1 Flash）；未单独设置的普通子代理继承主模型。新增供应商入口保留 

## 星数曲线

```mermaid
xychart-beta
    title "nanbo0ne/O.R.C.A-for-Windows 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-02"]
    y-axis "stars" 12 --> 15
    line [14, 13, 13]
```

2026-12-03 14 → 2027-01-02 13（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `6d1daf9a8e3b` · [字段定义](../../DATASET.md)*
