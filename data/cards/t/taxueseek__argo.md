# taxueseek/argo

⭐ 298 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/taxueseek/argo) · 组织维护 · 中文 README

**为 AI agent 提供跨 300+ 源的搜索、深研与证据核验**

Argo 是面向 AI agent 的开源本地+网络搜索、网页抓取与证据核验引擎：按查询的领域与语言路由到学术、金融、代码、新闻等数百个源，覆盖 18 种语言，支持本地文件与代码检索（local-seek）；无 API key 时回退到免 key 引擎，并对抓取的整页文本做事实核验（--verify/--numverify）。以 MCP 服务器（15 个工具）、CLI 与 Skill 三种形态提供，内置 argo-rank 排序库，含 fast/auto/deep/budget 四种预算模式与 SSRF 防护、密钥脱敏等默认安全措施。需 Python 3.9+ 与 Node.js 18+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨数百个源的领域+18 语言查询路由，含学术/金融/代码分类通道
- 整页抓取的事实核验（--verify）与数值交叉校验（--numverify）
- 免 key 引擎回退，可选 DeepSeek/Tavily/Exa 等密钥
- MCP（15 工具）/CLI/Skill 三种接入形态，40%+ token 压缩的 agent 输出

## 适用场景

- 让 Claude Code/Cursor 等 agent 具备带证据核验的网络搜索能力
- 生成带引用清单与质量门控的深度研究档案
- 用 BM25F+FTS5 检索本地笔记与代码
- 无人值守批处理场景下按每日/每月配额限制搜索开销

## 场景标签

`网页抓取` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L33: **Argo** is an open-source **local + web search**, web-fetch, and evidence-verification engine **purpose-built for 
> L38: > - **Built for Agent Context**: Self-describing offline flags (`argo search --schema`), lossless compact `--yaml` 
> L47:   claude mcp add argo -- npx -y argo-search

## 星数曲线

```mermaid
xychart-beta
    title "taxueseek/argo 星数(近 14 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 284 --> 298
    line [285, 286, 287, 291, 292, 293, 294, 293, 295, 294, 295, 296, 297, 297]
```

2026-11-25 285 → 2026-12-24 297（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `bf3ba9c5eda9` · [字段定义](../../DATASET.md)*
