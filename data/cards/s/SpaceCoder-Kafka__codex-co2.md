# SpaceCoder-Kafka/codex-co2

⭐ 59 · JavaScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/SpaceCoder-Kafka/codex-co2) · [官网](https://spacecoder-kafka.github.io/codex-co2/) · 个人维护 · 中文 README

**让团队通过浏览器共享同一条 Codex 会话协作编程**

面向 Codex Desktop 用户的会话共享工具：分享者在本机保持官方 Codex Desktop 运行，安装 Co² 后选择一条会话生成邀请，协作者用浏览器加入并直接向同一个 AI 编程 Agent 发消息，消息可设逐条审批，会话历史与新回复保持同步，并提供「导入到我的 Codex」导出独立副本。通过本地接口或桥接插件接入，出站 TLS 中继或内网 HTTP 传输。预览支持共享 Claude Code 会话。macOS 提供 Homebrew 安装与 DMG，Windows 提供 Releases 下载（未签名）。MIT 许可，声明为非 OpenAI 官方的独立实验项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 协作者无需安装与登录 Codex，浏览器直接加入会话
- 会话历史与新回复实时同步，工具审批仍由分享者掌控
- 支持「导入到我的 Codex」导出独立副本继续推进
- 预览支持共享 Claude Code 会话与跨 Agent 协作

## 适用场景

- 团队结对编程时多人向同一个 Agent 补充上下文
- 工作交接时把会话导出为副本不丢上下文
- 评审者在浏览器中跟进 Agent 的回复和附件

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L4:  团队成员用浏览器加入你正在进行的 Codex 会话，直接与同一个 AI 编程 Agent 对话。
> L73: Co² 接入你已经打开的 Codex Desktop，不会重启、修补或替换它；接口不兼容时直接停止接入。只共享你选中的那条会话，协作者的消息进入原会话，Agent 始终在你的电脑上运行。
> L68:   D["官方 Codex Desktop<br/>（已在运行，不做修补）"] <-- "现有本地接口<br/>或桥接插件" --> H["Co² 主机应用"]

## 星数曲线

```mermaid
xychart-beta
    title "SpaceCoder-Kafka/codex-co2 星数(近 11 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-19"]
    y-axis "stars" 39 --> 60
    line [40, 45, 46, 49, 48, 52, 55, 56, 58, 59, 59]
```

2026-11-25 40 → 2026-12-19 59（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9bae317ddce5` · [字段定义](../../DATASET.md)*
