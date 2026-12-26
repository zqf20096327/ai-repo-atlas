# aiguozhi123456/juso-search

⭐ 33 · TypeScript · MPL-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/aiguozhi123456/juso-search) · [官网](https://aiguozhi123456.github.io/juso-search/) · 个人维护 · 中文 README

**给人与本地 AI 智能体共用的双面搜索聚合浏览器扩展**

Juso（双面搜）是一个 Manifest V3 浏览器扩展，将传统搜索引擎、站外搜索、自定义引擎、AI 搜索 API、AI 对话站点与聚合实例统一为可切换的搜索来源；人类用户在一个入口搜索与切换，本地智能体经 Agent Bridge 通过 CLI Skill 或 MCP Server（pip 安装 juso-search）调用 AI 搜索 API 或提取传统引擎结果。密钥保存在 chrome.storage.local，不提供给智能体；Agent Bridge 默认关闭，仅监听回环地址。Chrome Web Store 可安装，也提供 GitHub Release 与源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六类搜索来源统一接入与 SERP 内快切（Google/Bing/Baidu/抖音/小红书/哔哩哔哩/Yandex/DuckDuckGo）
- Agent Bridge 提供 CLI Skill 与 MCP Server 两种智能体接入方式，密钥不离开扩展
- 聚合实例支持多成员并行检索、去重并经重排服务排序
- 本地缓存与可重放的搜索历史

## 适用场景

- 在搜索结果页直接切换 Google、Bing、百度等来源
- 把 Tavily、Exa 等 AI 搜索 API 变成可快切的搜索体验
- 让本地 AI 智能体通过浏览器检索搜索引擎结果
- 用带 %s 的自定义网址当搜索引擎使用

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L16: Juso 是一个开源的双面搜索产品：它让人类用户在同一入口选择、切换传统搜索引擎、站外搜索（Site Instance）、自定义引擎、AI 对话引擎与已配置的 AI 搜索服务；也让本地 AI 智能体通过同一台浏览器调用 AI 搜索
> L101: 1. 按上面的步骤在 **装有 Juso 的 Chromium 系浏览器**（Chrome / Edge / Chromium 等）中安装并启用扩展。使用 `engine-search` 检索传统搜索引擎无需配置 AI 搜索服务
> L104: 智能体接入有 **CLI Skill** 与 **MCP Server** 两种方式，二选一即可。两者走同一个 Agent Bridge 与同一套 action（随版本增长，运行时发现），密钥同样不离开扩展。

## 星数曲线

```mermaid
xychart-beta
    title "aiguozhi123456/juso-search 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-22", "2026-12-23", "2026-12-26"]
    y-axis "stars" 30 --> 34
    line [31, 32, 33, 33]
```

2026-11-27 31 → 2026-12-26 33（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `ca325e6cd6c8` · [字段定义](../../DATASET.md)*
