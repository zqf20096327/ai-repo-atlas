# melih-unsal/nightskill

⭐ 49 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/melih-unsal/nightskill) · [官网](https://melih-unsal.github.io/nightskill/) · 个人维护

**让 agent 一次学会任意桌面/网页应用并生成 MCP 工具**

nightskill 通过各操作系统的无障碍 API（视觉作回退）在沙箱中探索一次应用，把发现的操作路径转成经过测试的 MCP 服务器与 SKILL.md 技能文件，供 Claude Code、Codex、Gemini CLI 等 MCP 客户端以单次工具调用使用。工具在应用全新副本上测试通过两次才发布；危险操作等待用户 approve；支持 heal 自动修复、record 示范教学、QA 模式和技能 hub 分享。需 Python 3.12；桌面应用在 Linux 上需 Docker 或 xvfb 等系统包；模型可用 Anthropic/OpenAI/Gemini 或经 Ollama/vLLM 本地运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 探索一次应用即生成 MCP 服务器与 Agent Skills，工具经真实副本双重测试后才发布
- 读无障碍树而非截图，13 个应用中 11 个学习成本低于 $0.40
- record 示范教学、heal 夜间修复、QA 模式输出 JUnit 报告
- 内置技能 hub：已学习应用可直接安装，支持社区分享与 SHA-256 校验

## 适用场景

- 让编码 agent 用一条工具调用操作无 API 的内部后台或桌面程序
- 应用界面变更后夜间自动检测并修复失效工具
- 录制一次浏览器操作，把它固化为可复用的测试工具
- 为常用 Web 应用生成带测试的 MCP 工具集并与团队分享

## 场景标签

`GUI 自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13:  Turn any app, even one with no API, into tested MCP tools your coding agent can call.
> L28: nightskill explores a web or desktop app once, in a sandbox, and writes an MCP server and Agent Skills for it.
> L29: Every tool is tested on a fresh copy of the app before it ships. Claude Code, Codex, Gemini CLI or any MCP client

## 星数曲线

```mermaid
xychart-beta
    title "melih-unsal/nightskill 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 35 --> 44
    line [36, 43]
```

2026-12-18 36 → 2026-12-19 43（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9408fd18fff2` · [字段定义](../../DATASET.md)*
