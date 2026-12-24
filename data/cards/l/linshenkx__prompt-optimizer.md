# linshenkx/prompt-optimizer

⭐ 44,063 · TypeScript · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/linshenkx/prompt-optimizer) · [官网](https://prompt.always200.com) · 个人维护 · 中文 README

**为写 AI 提示词的用户提供优化、测试与多模型对比**

Prompt Optimizer 是提示词优化工具：从手写、模板、本地导入或 Prompt Garden 获取提示词，经一键优化、变量模板复用、多轮对话测试、Arena 多模型对比与评估流水线改进提示词，并可保存为带版本历史的收藏资产。支持 Web、桌面、Chrome 扩展与 Docker 四种形态；数据默认本地存储，模型请求发往用户配置的服务。另提供 MCP 服务器（需 Node.js 24–26），供 Claude Desktop/Codex/Cursor 等客户端复用已有模型配置与收藏。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 5.2 天,年发版 41,31 位贡献者
- 涨星:近 1 天 **+165**(自 20261016 起算)
- 平台:— · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 四种使用方式：Web 应用、桌面应用、Chrome 扩展、Docker 部署
- Arena 同一任务多模型对比与评估驱动的智能改写
- MCP 服务器（stdio）复用桌面/端已有模型、收藏与历史
- 支持 T2I/I2I/多图生成与视频提示词工作区

## 适用场景

- 优化提示词并对比前后输出结构是否改进
- 用变量模板一次优化、跨输入复用
- 同一提示词给多个模型跑分比较以选型
- 让 MCP 客户端复用已有配置做提示词优化与 A/B 测试

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L31: Prompt Optimizer is a powerful AI prompt optimization tool that helps you write better AI prompts and improve the q
> L71: - 🧩 **MCP Integration**: Connect Claude Desktop, Codex, Cursor, and other MCP clients via `@prompt-optimizer/mcp-se
> L172: With the redesigned `@prompt-optimizer/mcp-server` (requires Node.js 24–26), AI assistants can directly reuse your

## 星数曲线

```mermaid
xychart-beta
    title "linshenkx/prompt-optimizer 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 42143 --> 44187
    line [42313, 42496, 42601, 42669, 42738, 42795, 42873, 42982, 43099, 43150, 43195, 43240, 43308, 43445, 43510, 43558, 43596, 43628, 43702, 43729, 43805, 43831, 43856, 43909, 43960, 43986, 44017]
```

2026-11-25 42,313 → 2026-12-24 44,017（+1,704）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `0992fb75cc84` · [字段定义](../../DATASET.md)*
