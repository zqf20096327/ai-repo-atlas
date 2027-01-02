# CorvinLabs/CorvinOS

⭐ 27 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/CorvinLabs/CorvinOS) · [官网](https://corvin-labs.com) · 组织维护

**为 Claude Code 提供跨会话记忆与步骤门控的自托管 agentic 平台**

自托管的 agentic 平台，定位为 Claude Code 的'放大器'：跨会话记录每轮对话（session ledger），在引擎启动前通过 house rules 与数据流门控进行检查，检查结果写入知识库与哈希链审计轨迹供下轮使用，并按轮次选择模型、预置上下文。提供 VS Code/PyCharm 插件与浏览器独立控制台，支持连接 Discord/Telegram/WhatsApp/Slack/Email，内置语音模型。以 git clone + install.sh 形式分发，无 PyPI 包，需 Python 3.11+。声明按 GDPR 与 EU AI Act 设计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨会话逐字记录的 session ledger 记忆机制
- 每步变更前的规则与数据流门控检查
- 哈希链审计轨迹与知识库回读
- VS Code/PyCharm 插件与独立浏览器控制台两种形态

## 适用场景

- 在编辑器中通过对话与 agent 协作处理文档、表格、幻灯片
- 需要可回读的决策与审计记录的团队开发流程
- 通过消息平台接入 Claude Code agent

## 场景标签

`编码 Agent` `AI 助手` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3:  CorvinOS is an amplifier for Claude Code.
> L40: Claude Code is a fixed model. CorvinOS makes it better every day by building the environment around it: it remember
> L51: - **Rules before every engine.** House rules and a data-flow gate check before an engine starts; the path gate hook

## 星数曲线

```mermaid
xychart-beta
    title "CorvinLabs/CorvinOS 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-19", "2027-01-02"]
    y-axis "stars" 25 --> 28
    line [26, 27, 27]
```

2026-12-04 26 → 2027-01-02 27（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `496b1f06ec51` · [字段定义](../../DATASET.md)*
