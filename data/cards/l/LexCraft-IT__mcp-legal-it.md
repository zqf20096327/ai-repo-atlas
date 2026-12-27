# LexCraft-IT/mcp-legal-it

⭐ 37 · Python · MPL-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/LexCraft-IT/mcp-legal-it) · [官网](https://lexcraft-it.github.io/mcp-legal-it/) · 组织维护

**面向意大利法律场景的 MCP 服务器与 Claude 插件**

提供 233 个工具供 MCP 客户端中的 LLM 调用：读取 Normattiva 与 EUR-Lex 的现行法规文本、查询最高法院/宪法法院/欧盟法院判例、执行利息与重估等法定计算、生成 100 类文书模板与 GDPR 文档。以本地 stdio 服务器运行，通过 uv 自动管理 Python 3.12 与依赖；Claude Code 插件额外提供 30 个引导流程、9 个命令与 6 个 agent，并含未核实引用拦截机制。不覆盖大区法律，TAR 与国务委员会在线查询被停用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 233 个工具覆盖法规检索、判例查询、法定计算、文书与 GDPR 文档生成
- 作为 MCP 服务器与 Claude 插件提供，支持 .mcpb 本地安装与 Docker 部署（HTTP 端口 8000）
- Claude Code 插件含 30 个引导流程、9 个命令、6 个 agent 与未核实引用拦截
- 发布 OpenAI bundle（42 个 skill）供 Codex CLI 与 ChatGPT 使用

## 适用场景

- 计算法定利息、重估与诉讼费用
- 检索 Cassazione 与欧盟法院最新判例
- 生成法律文书模板与 GDPR 合规文档
- 在本地服务器上向 LLM 提供意大利法律一手来源

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L21: Un’IA che cita a memoria una norma può sbagliare. Con Legal IT va a leggerla alla fonte: il testo vigente da Normat
> L25: Mette a disposizione **233 strumenti**, che l’IA sceglie da sola quando le fai una domanda.
> L50: > **Prima volta?** La guida passo passo porta da zero a Legal IT funzionante in Claude Code, nel terminale o nella 

## 星数曲线

```mermaid
xychart-beta
    title "LexCraft-IT/mcp-legal-it 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-12-09", "2026-12-12", "2026-12-19", "2026-12-21", "2026-12-27"]
    y-axis "stars" 32 --> 38
    line [33, 34, 35, 36, 37, 37]
```

2026-11-23 33 → 2026-12-27 37（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `6ac0429f95a9` · [字段定义](../../DATASET.md)*
