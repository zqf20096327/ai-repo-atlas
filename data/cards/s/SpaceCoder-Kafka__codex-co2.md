# SpaceCoder-Kafka/codex-co2

⭐ 60 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/SpaceCoder-Kafka/codex-co2) · [官网](https://spacecoder-kafka.github.io/codex-co2/) · 个人维护 · 中文 README

**与团队浏览器共享 Codex 会话的协作工具**

Codex Co² 是一个独立实验项目（非 OpenAI 官方产品），让分享者把本机正在运行的官方 Codex Desktop 会话共享给团队成员，协作者通过浏览器加入并向同一个 AI 编程 Agent 发消息，无需安装或登录 Codex。主机应用通过现有本地接口或桥接插件接入 Codex Desktop，不做修补替换；支持公网 TLS 中继或仅内网 HTTP 分享、邀请审批、逐条消息审批、问答导出为离线 HTML/Markdown。分享者需 macOS 或 Windows，Agent 始终在分享者电脑上运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 团队成员用浏览器加入同一条 Codex 会话并直接向 Agent 发消息
- 支持公网 TLS 中继与仅内网两种分享方式，邀请默认需主人批准
- 可勾选导出问答为离线 HTML/Markdown，或导入到自己的 Codex 继续
- 预览支持 Claude Code、DeepSeek Harness 的会话共享与 Agent 互通

## 适用场景

- 团队结对编程：同事跟进对话并补充指令
- 现场评审：评审者在浏览器中查看回复、附件与引用文件
- 保存有价值对话并导入自己的 Codex 继续

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L4:  团队成员用浏览器加入你正在进行的 Codex 会话，直接与同一个 AI 编程 Agent 对话。
> L69:   D["官方 Codex Desktop<br/>（已在运行，不做修补）"] <-- "现有本地接口<br/>或桥接插件" --> H["Co² 主机应用"]
> L74: Co² 接入你已经打开的 Codex Desktop，不会重启、修补或替换它，接口不兼容时直接停止接入。正常分享时追问进入原会话，选用 Fork 分享 可把追问留在共享分支，Agent 始终在你的电脑上运行。

## 星数曲线

```mermaid
xychart-beta
    title "SpaceCoder-Kafka/codex-co2 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-23", "2027-01-01"]
    y-axis "stars" 47 --> 61
    line [49, 48, 52, 55, 56, 58, 59, 60, 60]
```

2026-12-02 49 → 2027-01-01 60（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `c246b54507e6` · [字段定义](../../DATASET.md)*
