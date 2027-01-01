# terry2010/opencode-free-search

⭐ 4 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/terry2010/opencode-free-search) · [官网](https://www.npmjs.com/package/opencode-free-search) · 个人维护

**给 OpenCode 编码代理提供无密钥 25 引擎网页搜索插件**

OpenCode 插件，把内置 websearch 经由 25 个免费引擎的故障感知回退链路由，并提供 free_search/free_fetch/free_search_test 三个工具：可固定引擎、跨引擎并行 fan-out 并按共识排序去重，每条结果标注实际服务的引擎。支持自定义回退链、禁用引擎、可选 API key、缓存 TTL 与用户级 ~/.free-search/config.json 配置。npm 安装，MIT 许可。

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

- 25 个免费引擎的回退链，按故障类别记忆冷却，无需 API key
- engine:"all" 并行 fan-out，按跨引擎共识排序去重
- free_fetch 将网页转为干净 markdown，free_search_test 做实时引擎健康探测
- 统一配置文件 ~/.free-search/config.json 与插件选项分层覆盖

## 适用场景

- 让编码代理在无 API key 环境下搜索网络资料
- 高价值查询做多引擎共识交叉验证
- 检测当前网络下哪些免费搜索引擎可用及延迟

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **Keyless multi-engine web search for OpenCode — 25 free engines, no API keys, failure-aware fallback.**
> L5: Routes OpenCode's built-in websearch through a resilient multi-engine chain and gives your agent explicit search too

## 星数曲线

```mermaid
xychart-beta
    title "terry2010/opencode-free-search 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-31 4 → 2027-01-01 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ffe004bb43eb` · [字段定义](../../DATASET.md)*
