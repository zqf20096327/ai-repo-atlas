# Stason1985/prompt-compressor

⭐ 3 · Python · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/Stason1985/prompt-compressor) · [官网](https://optimizator.spru.site/) · 个人维护

**为 AI agent 压缩冗长 prompt 的技能/MCP 服务，节省 20-60% tokens**

以 Agent skill（SKILL.md）、MCP 服务器与 CLI 三种形态提供 prompt 压缩：将冗长模糊的任务描述压成短指令，保留数字、名称、文件、链接与禁止性约束。压缩为基于规则与本地词典的确定性处理，不调用外部 LLM。仓库本体只是 stdio 薄客户端，实际压缩通过公共 MCP 端点完成；支持 Claude Code/Claude Desktop/Cursor/Windsurf/VS Code/Continue 等客户端配置。安装免费，使用按包计费（Telegram 机器人售卖许可 key）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4 个 MCP 工具：spru_prepare/squeeze/coach/decompose，压缩等级 none/low/medium/high 可选
- 确定性规则压缩，不使用外部 LLM；事实与禁止项在任意压缩等级下保留
- 提供公共 MCP 端点、HTTP API、npm/PyPI CLI 与 stdio 本地代理多种接入方式
- 官方 MCP Registry 清单及 server card 已发布

## 适用场景

- 给 Claude Code 或 Cursor 的 agent 精简冗长的任务 prompt 以减少 token 消耗
- 把长篇需求拆解为中心思想、子任务与完成标准
- 对任务描述给出写作改进建议

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L19: MCP-сервер и клиент, которые сжимают размытую формулировку задачи в короткую
> L34: Репозиторий содержит только тонкий клиент: он поднимает stdio-транспорт и
> L176: - Сжатие детерминированное, на правилах и локальных словарях — внешние LLM

## 星数曲线

```mermaid
xychart-beta
    title "Stason1985/prompt-compressor 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `04988278ad08` · [字段定义](../../DATASET.md)*
