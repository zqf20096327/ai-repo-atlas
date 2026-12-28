# dsh-plugin-lab/dsh-zhihu-search

⭐ 23 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/dsh-plugin-lab/dsh-zhihu-search) · [官网](https://zl-vertex.feishu.cn/wiki/VDGtwUOzIiWNEUkXiGHcvzYDnLc) · 组织维护 · 中文 README

**给 DSH 接入知乎站内/全网搜索与直答的插件**

基于知乎开放平台官方 API 的 DSH（DeepSeek Harness）插件，为宿主模型注册三个工具：zhihu_search（站内检索，支持排序与时间过滤）、zhihu_global_search（全网索引，按域名过滤）、zhihu_zhida（直答生成式回答）。搜索类工具返回带 URL 的结构化来源条目，插件还提供宿主插件页内的密钥配置、凭据分层解析与隐藏原生 web_search 开关。需 Node ≥20 与指定版本线的 DSH 宿主，Access Secret 需在知乎开放平台获取，各接口有每日配额。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个工具：站内检索、全网索引检索、直答，模型按问题类型自行选择
- 搜索结果返回结构化来源条目（标题/链接/摘要/作者/点赞数等），每条带 URL
- 密钥写入 DSH 凭据存储，支持环境变量/凭据存储/.env 分层解析
- 提供隐藏宿主原生 web_search/web_fetch 的开关

## 适用场景

- 让 DSH 里的模型检索知乎站内的问答与文章并引用出处
- 按域名过滤查找特定网站上的公开资料
- 对复杂中文问题使用直答做先检索再总结的回答

## 场景标签

 · 领域:LLM 基础设施/工具插件

## 证据(README 行号)

> L7:  赋予 DeepSeek Harness 检索知乎社区的能力
> L25: 搜索不幻觉，引用有出处。给 DSH 装上知乎：站内检索、全网检索与直答三个工具，返回可引用的来源列表，而不是一段无法核对的摘要。
> L34: 装上后模型多出三个工具：

## 星数曲线

```mermaid
xychart-beta
    title "dsh-plugin-lab/dsh-zhihu-search 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-12-22", "2026-12-27", "2026-12-28"]
    y-axis "stars" 20 --> 24
    line [21, 22, 23, 23]
```

2026-11-29 21 → 2026-12-28 23（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `f64fb67efcb3` · [字段定义](../../DATASET.md)*
