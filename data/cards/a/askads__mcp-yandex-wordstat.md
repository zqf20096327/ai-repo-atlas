# askads/mcp-yandex-wordstat

⭐ 15 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/askads/mcp-yandex-wordstat) · [官网](https://www.npmjs.com/package/mcp-yandex-wordstat) · 组织维护

**连接 AI 应用与 Yandex Wordstat 搜索需求数据的 MCP 服务器**

通过 MCP 协议向 Claude、Cursor、Codex、VS Code 等 AI 应用提供 Yandex Wordstat 数据：查询量、相关短语、按日/周/月的动态趋势、区域分布与区域目录，共五个只读工具。数据经 Yandex Cloud Search API 获取，无需 Direct 广告账户或 OAuth；本地通过 npx 运行，需要 Node.js 20+、Yandex Cloud API key 与 folder ID。单次调用只处理一个短语，API 配额按 key 共享。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五个只读工具：相似查询、需求动态、区域分布、区域目录、raw_request
- 经 Yandex Cloud Search API 读取数据，不依赖 Direct 广告账户
- 提供 Codex/Claude Code CLI 添加命令与 Claude Desktop/Cursor/VS Code 的 JSON 配置说明
- 内置 429/5xx 重试（最多 3 次）与区域目录缓存

## 适用场景

- 查询关键词的月搜索量并获取相似查询列表
- 分析关键词按月/周的季节性趋势
- 对比不同城市/地区对某主题的搜索需求
- 区分设备类型对比查询动态

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L8: **Яндекс Вордстат MCP** подключает AI-приложение к статистике поискового спроса Яндекса. Спросите, как часто ищут фр
> L129: Ничего в Яндекс Вордстате. Все пять инструментов (топ и похожие запросы, динамика спроса, распределение по региона

## 星数曲线

```mermaid
xychart-beta
    title "askads/mcp-yandex-wordstat 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-16", "2026-12-30", "2026-12-31"]
    y-axis "stars" 10 --> 16
    line [11, 13, 14, 15, 15]
```

2026-12-02 11 → 2026-12-31 15（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `2ccff0cbd848` · [字段定义](../../DATASET.md)*
