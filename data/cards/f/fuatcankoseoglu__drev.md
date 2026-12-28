# fuatcankoseoglu/drev

⭐ 16 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/fuatcankoseoglu/drev) · [官网](https://fuatcankoseoglu.com/drev) · 个人维护

**让 Claude Code 会话可移植的 CLI：跨机器分享与续接**

一个 npm 分发的 Node CLI，把 Claude Code 的会话记录（JSONL 转录、工具调用、编辑历史）写入团队 Git 仓库，接收方运行 drev resume 后自动重写路径（含跨 OS 约定）、放置会话文件并调起 claude --resume 续接。内置 Claude Code skill 支持对话内自然语言触发，SessionEnd hook 提供尽力而为的自动分享；推送前做常见密钥脱敏，可导出无依赖的静态 HTML 转录供无 Claude Code 的协作者阅读。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 会话以 Git 仓库持久化，接收方可继续提问或换路径推进
- resume 时重写跨机器/跨 OS 路径并调起 claude --resume
- 推送前对 Anthropic/OpenAI/GitHub/AWS/Slack 等密钥脱敏，可 scrub 重写历史
- SessionEnd hook 自动分享（白名单机制），作者声明其可靠性为已知问题

## 适用场景

- 把长时间调试会话完整交接给队友
- 同事休假时接手其未完成的功能开发会话
- 在公司 PC 和家用笔记本之间续接同一会话
- 给 PM/设计导出 HTML 转录做评审

## 场景标签

 · 领域:开发者工具/LLM 工作流

## 证据(README 行号)

> L13: **Drev makes Claude Code sessions portable: share one with a friend or teammate, or resume it yourself on any machi
> L19: The bundled Claude Code skill makes the flow feel native: just say *"save this session as foo"* and Claude runs `dr
> L71: Drev pulls the latest, rewrites every path from your machine to theirs (including the OS conventions if you're on d

## 星数曲线

```mermaid
xychart-beta
    title "fuatcankoseoglu/drev 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-28"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-27 16 → 2026-12-28 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `874e2c4b64ed` · [字段定义](../../DATASET.md)*
