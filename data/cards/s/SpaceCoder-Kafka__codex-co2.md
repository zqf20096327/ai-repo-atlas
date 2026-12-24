# SpaceCoder-Kafka/codex-co2

⭐ 60 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/SpaceCoder-Kafka/codex-co2) · [官网](https://spacecoder-kafka.github.io/codex-co2/) · 个人维护 · 中文 README

**把 Codex 会话共享给团队浏览器协作的桌面工具**

为官方 Codex Desktop 提供多人协作能力的桌面应用：分享者保持 Codex Desktop 运行，Co² 通过现有本地接口或桥接插件接入指定会话，不修补、不替换原程序；协作者经公网 TLS 中继或内网 HTTP 用浏览器加入，向同一 Agent 发消息，无需安装或登录 Codex。支持邀请审批、逐条消息审批、会话级共享范围控制，并可将对话导入 Claude Code、DeepSeek Harness 等其他 Agent 继续执行。macOS/Windows 提供 DMG、Cask 与安装包。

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

- 浏览器端多人共享同一 Codex 会话，无需安装与登录
- 接入现有 Codex Desktop，不重启、修补或替换
- 邀请审批与逐条消息审批，工具审批保留在 Desktop
- 支持将会话导入 Claude Code / DeepSeek Harness 作为独立副本继续

## 适用场景

- 团队结对编程：同事直接向同一编程 Agent 补充指令
- 工作交接：用另一台电脑的 Agent 导入对话继续推进
- 现场代码评审：评审者在浏览器跟进回复与附件

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L4:  团队成员用浏览器加入你正在进行的 Codex 会话，直接与同一个 AI 编程 Agent 对话。
> L69:   D["官方 Codex Desktop<br/>（已在运行，不做修补）"] <-- "现有本地接口<br/>或桥接插件" --> H["Co² 主机应用"]
> L74: Co² 接入你已经打开的 Codex Desktop，不会重启、修补或替换它；接口不兼容时直接停止接入。只共享你选中的那条会话，协作者的消息进入原会话，Agent 始终在你的电脑上运行。

## 星数曲线

```mermaid
xychart-beta
    title "SpaceCoder-Kafka/codex-co2 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-23", "2026-12-24"]
    y-axis "stars" 38 --> 62
    line [40, 45, 46, 49, 48, 52, 55, 56, 58, 59, 60, 60]
```

2026-11-25 40 → 2026-12-24 60（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e48d8a1147b1` · [字段定义](../../DATASET.md)*
