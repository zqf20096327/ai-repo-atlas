# CorvinLabs/CorvinOS

⭐ 27 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/CorvinLabs/CorvinOS) · [官网](https://corvin-labs.com) · 组织维护

**自托管 Agent 工作环境：为 Claude Code 提供记忆、门控与审计**

自托管的 Python 项目（3.11+），定位为 Claude Code 的外围环境层：跨会话逐字记录每轮对话供下次启动读取，在引擎启动前经规则与数据流门控检查，通过 Claude Code 自身 hook 机制挂钩路径门控，检查结果写入知识库与哈希链审计轨迹。提供 VS Code/PyCharm 扩展与浏览器独立控制台两种形态，支持连接 Discord/Telegram/WhatsApp/Slack/Email，并宣称按架构满足 GDPR 与 EU AI Act。安装走 git clone 加 shell 脚本，无 PyPI 包。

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

- 跨会话记忆：每轮记录于工作目录之外，每次启动读取新视图
- 规则门控与路径门控（经 Claude Code hook 机制）+ 哈希链审计轨迹
- VS Code/PyCharm 扩展与独立浏览器控制台两种使用形态
- 安装器自检自愈：校验、跳过健康项并修复异常，更新失败自动回滚

## 适用场景

- 让 Claude Code 在多次会话间保留记忆与检查结论
- 在代码变更步骤前加规则与数据流检查门控
- 通过 Discord/Telegram/Slack 等消息渠道接入 Agent
- 按架构要求满足 GDPR 与 EU AI Act 的合规留痕

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3:  CorvinOS is an amplifier for Claude Code.
> L5:  It remembers across sessions, puts a gate in front of every step that changes something,
> L51: - **Rules before every engine.** House rules and a data-flow gate check before an engine starts; the path gate hook

## 星数曲线

```mermaid
xychart-beta
    title "CorvinLabs/CorvinOS 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-19", "2026-12-27"]
    y-axis "stars" 24 --> 28
    line [25, 26, 27, 27]
```

2026-11-28 25 → 2026-12-27 27（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `a905ce1fc20c` · [字段定义](../../DATASET.md)*
