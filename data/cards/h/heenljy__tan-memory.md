# heenljy/tan-memory

⭐ 35 · JavaScript · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/heenljy/tan-memory) · 个人维护 · 中文 README

**给 AI Agent 的本地长期记忆：零依赖、可溯源到原句**

以关键词匹配（非语义理解）为核心的本地记忆系统，记忆以明文 Markdown/JSONL/JSON 存储，可人工查看编辑。每条记忆可回溯到会话原文的出处（会话归档 + 定位读回）。同一引擎提供六种接入形态：DSH 插件（原生自动注入）、Claude Code 钩子（钩子注入）、MCP over stdio/HTTP、JavaScript 库与 CLI。检索 v2 返回相关性分数、匹配词与命中片段；支持冷却、Sticky、注入预算等路由控制。依赖 Node.js 20+，关键词词表需人工维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 记忆可溯源：会话原文归档后按关键词定位并读回原句
- 六种接入形态共用一份引擎与记忆文件（DSH/Claude Code/MCP/JS 库/CLI）
- 零第三方运行时依赖，数据为本地明文文件
- 自动注入路由：排除词、冷却轮数、Sticky 与注入预算

## 适用场景

- 长期编程 Agent 保留项目约定与技术决策
- 研究助手按主题整理阶段结论与出处
- 创作陪伴类 Agent 维护用户偏好与角色设定
- 换宿主时保留同一份本地记忆库

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L16: 跨会话保存稳定偏好和项目决策，按当前话题带入相关记忆。记忆保存在本地文件里，可以直接查看、编辑和备份。核心引擎零第三方运行时依赖。
> L18: **同一份引擎，六种接入方式**：DSH 插件（桌面 / Android，原生自动注入）· Claude Code 钩子（自动注入）· MCP over stdio · MCP over Streamable HTTP（ChatG
> L66: - **注册工具** —— 有它，模型才能主动调 `memory_search` 这类工具；

## 星数曲线

```mermaid
xychart-beta
    title "heenljy/tan-memory 星数(近 5 点)"
    x-axis ["2026-12-09", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1 --> 31
    line [3, 14, 17, 29, 29]
```

2026-12-09 3 → 2027-01-02 29（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `e91f567750df` · [字段定义](../../DATASET.md)*
