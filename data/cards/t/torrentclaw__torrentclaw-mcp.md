# torrentclaw/torrentclaw-mcp

⭐ 22 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/torrentclaw/torrentclaw-mcp) · 组织维护

**给 AI 助手接入 TorrentClaw 种子与流媒体搜索的 MCP 服务器**

TorrentClaw 的官方 Model Context Protocol 服务器，以 stdio 本地运行（npx），调用公共 TorrentClaw API。提供 5 个工具（带过滤的影视搜索、自动补全、热门/最新内容、由 info hash 获取 .torrent URL）、2 个资源与 5 个提示词，返回种子元数据、magnet 链接与按国家的流媒体上映信息；自身不做下载。无 key 可搜索但结果缺少 info hash 与 magnet 且限速较低，免费 key 由官网注册获取。MIT 许可，提供 npm 包与源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 个 MCP 工具：过滤搜索、补全、热门/最新、.torrent URL 获取
- 结果来自聚合 30+ 来源、匹配 TMDB 元数据并按质量评分的 TorrentClaw
- 按 country 参数返回流媒体/租赁/购买上映信息
- 兼容任何能启动 stdio 服务器的 MCP 客户端

## 适用场景

- 在 Claude Desktop / Cursor 中用自然语言搜索电影剧集种子
- 比较各 release 的经过验证的音视频质量
- 查询某影片在哪些平台可观看

## 场景标签

 · 领域:媒体搜索/种子工具

## 证据(README 行号)

> L11: **torrentclaw-mcp** (`@torrentclaw/mcp`) is the official Model Context Protocol server for TorrentClaw. It is for p
> L16: TORRENTCLAW_API_KEY=your-key npx -y @torrentclaw/mcp@0.2.4

## 星数曲线

```mermaid
xychart-beta
    title "torrentclaw/torrentclaw-mcp 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-13", "2026-12-14", "2026-12-19", "2026-12-24", "2026-12-30", "2027-01-02"]
    y-axis "stars" 17 --> 23
    line [18, 19, 20, 19, 20, 21, 22, 22]
```

2026-12-04 18 → 2027-01-02 22（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c7f746856598` · [字段定义](../../DATASET.md)*
