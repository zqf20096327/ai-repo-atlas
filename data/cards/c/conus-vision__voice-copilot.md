# conus-vision/voice-copilot

⭐ 11 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/conus-vision/voice-copilot) · [官网](https://voice-copilot.conus.vision/) · 个人维护

**给 CLI 编程 agent 配的第二位监督者：拦截危险命令并以语音汇报**

Voice Copilot 监听 Claude Code、Codex 等 CLI 编程 agent 的事件流，用两个模型分工：廉价 narrator 每隔几秒语音播报 agent 正在做的事，Supervisor（CLI 中最强模型）在检查点审查会话。Supervisor+ 模式在危险命令执行前拦截（如 force push、DROP TABLE、写 .env）、维护任务风险清单在 agent 临近时提醒、用代码记录的检查运行数据核对 agent 的「完成」声明并给出语音评审。通过已登录的 CLI 复用模型，无需额外 API key，另提供本地浏览器面板与约 25 个 CLI 的一键启动。当前为 alpha 状态，语音输入在本构建中默认关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 命令执行前拦截：117 条命令规则表，agent 不能自批自己的命令
- 用代码记录的实际检查运行核对 agent 的完成声明
- 跨厂商第二意见：Codex 监督 Claude Code 或反之，各自用订阅
- narrator 语音播报支持英/西/法/乌克兰/俄语，可本地模型（Ollama 等）运行

## 适用场景

- 长时间自主运行的 agent 会话中及时听到并中断危险操作
- 不逐行读 diff 的情况下核对 agent 是否真的跑了测试
- 同时跟多个 agent 会话，靠语音播报判断何时介入

## 场景标签

`代码审查` `语音合成` · 领域:编码与开发

## 证据(README 行号)

> L11: Voice Copilot puts a second, stronger model beside the agent. **Supervisor+** keeps its
> L106: With Claude Code, Codex, OpenCode, Gemini CLI and Copilot CLI, both models run
> L183: - Has a Supervisor, the strongest model your CLI can run, review the agent at

## 星数曲线

```mermaid
xychart-beta
    title "conus-vision/voice-copilot 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-19", "2026-12-27", "2026-12-29"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 11, 10, 11, 12, 11, 11]
```

2026-12-03 10 → 2026-12-29 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `74c25554a9af` · [字段定义](../../DATASET.md)*
