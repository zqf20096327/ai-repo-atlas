# LeoMusk/wechat-rpa-bot-skill

⭐ 124 · 推送 2026-12-23 · [GitHub](https://github.com/LeoMusk/wechat-rpa-bot-skill) · [官网](https://yobot.yokoagi.com) · 组织维护 · 中文 README

**给 AI Agent 提供本地受控微信操作的 MCP/RPA 技能**

YokoAI 旗下 YoBot 开源的微信 RPA 技能：把微信桌面端封装为本机常驻服务（127.0.0.1:9922），以 29 个标准 MCP 工具与 REST API 暴露发消息、发文件、发真实语音气泡、联系人/群聊读取、群发任务、朋友圈读写等能力，供 WorkBuddy、Codex、Claude Code、OpenClaw、QClaw 等 Agent 接入调用。技术路线为操作系统原生 UI 自动化，不读微信数据库、不改内存、不 Hook、不碰私有协议；关键节点保留人工确认，仅处理运行期间采集的记录。面向个人、一人公司与小团队的存量私域低频运营。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 29 个 MCP 工具经本地 HTTP 端点暴露微信操作能力
- 原生 UI 自动化路线：不读数据库、不 Hook、不用私有协议
- 服务由安装器在用户桌面会话常驻并开机自启，Agent 仅作网络客户端
- 提供 Human-in-the-Loop 可视化控制台与企业智能体回调 API

## 适用场景

- 让已有 Agent 给客户或群聊发送消息、文件与语音
- 按好友标签创建低频定时群发任务并跟踪进度
- 读取运行期会话记录让 Agent 总结群聊与待办
- 企业自建智能体经 API 处理微信咨询并自动回复

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **YoBot WeChat RPA Bot Skill（`wechat-rpa-bot-skill`）是 YokoAI 旗下桌面端微信私域 AI 助理 YoBot 官方开源的纯本地微信 RPA / MCP 技能。** 它把你电脑上
> L24: - **MCP 原生 + 无头后端**：后台常驻，以标准 **MCP 工具（29 个）** 及 REST API 暴露微信能力（`http://127.0.0.1:9922/mcp`），宿主连上即原生可用。
> L42: **本技能的微信能力，由 YoBot 客户端对外开放或独立本地 MCP 服务 `yoko_rpa_mcp.exe` 对外提供。** 它在你的电脑上常驻（端口 `9922`），把「发消息 / 发文件 / 发真实语音气泡 / 好友状态

## 星数曲线

```mermaid
xychart-beta
    title "LeoMusk/wechat-rpa-bot-skill 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-24", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 112 --> 125
    line [113, 114, 116, 118, 120, 122, 123, 124, 124]
```

2026-12-03 113 → 2027-01-02 124（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `870afd1cd1fc` · [字段定义](../../DATASET.md)*
