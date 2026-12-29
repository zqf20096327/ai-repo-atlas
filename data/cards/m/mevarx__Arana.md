# mevarx/Arana

⭐ 14 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/mevarx/Arana) · [官网](https://arana.mevarx.xyz/) · 个人维护 · 中文 README

**为 AI agent 与脚本提供只读网页访问的 Rust CLI 与本地 MCP 服务器**

Arana 以 Rust CLI 和本地 MCP 服务器形式提供对公共网页内容的只读读取，覆盖 14 个平台/频道（GitHub、YouTube、Bilibili、Twitter、小红书、雪球、LinkedIn 等）共 40 个 action，每条结果附带来源 URL、后端尝试记录与结构化错误。设计上限制为只读，不发布、不登录、不请求密码；提供 `arana mcp` 本地 JSON-RPC 服务器（read_url/read_many/search 等 4 个工具），并为 11 个 agent 宿主提供技能与配置清单。发布档带 SHA-256 校验，但 README 声明实况验收门槛未完全达成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 14 个平台频道、40 个只读 action，输出统一 JSON 信封含来源 URL 与后端尝试记录
- 本地 MCP 服务器提供 read_url/read_many/search 等 4 个工具，经 stdio JSON-RPC 2.0 通信
- 为 11 个 agent 宿主提供共享技能与配置清单，并标注 exercised/documented/preview/blocked
- CSS 选择器结构化抽取，去除隐藏/脚本内容，--adaptive 支持改版后元素匹配

## 适用场景

- 让 AI agent 通过 MCP 读取公开网页与搜索结果
- 脚本化抓取视频字幕、社区帖子、股票行情、职位信息
- 对比多个版本发布并要求结果附带来源链接
- 为 agent 提供可溯源、只读的网络访问通道

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L7: Arana reads public web content — pages, repositories, posts, videos, subtitles, stock quotes, and jobs — across 14 p
> L93: `arana mcp` is a local, read-only server that speaks newline-delimited JSON-RPC 2.0 over stdio:
> L104: The repository ships one shared skill (`skills/arana/SKILL.md`) plus manifests and setup instructions for eleven h

## 星数曲线

```mermaid
xychart-beta
    title "mevarx/Arana 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-29"]
    y-axis "stars" 9 --> 15
    line [10, 11, 12, 13, 14, 14]
```

2026-11-30 10 → 2026-12-29 14（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `9b4cc37d2ec4` · [字段定义](../../DATASET.md)*
