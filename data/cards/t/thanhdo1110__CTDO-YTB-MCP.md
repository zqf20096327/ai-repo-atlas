# thanhdo1110/CTDO-YTB-MCP

⭐ 4 · TypeScript · MIT · 推送 2026-11-25 · [GitHub](https://github.com/thanhdo1110/CTDO-YTB-MCP) · 个人维护

**给 AI 客户端提供 YouTube 数据与管理工具的 MCP 服务器**

以 MCP 服务器形式向 Claude、Cursor 等 AI 客户端提供 46 个 YouTube 工具（3 种模式：4/13/46 个），覆盖搜索、字幕获取与翻译、评论挖掘、Outlier 视频/频道研究、SlotBlock 数据、SQLite FTS5+向量混合检索，以及通过 OAuth 2.0 管理自有频道（Studio 分析、批量改 SEO、上传视频、更换 Banner/缩略图、渲染 Apple HIG 风格封面）。零 API Key 模式基于 InnerTube 与 RSS，也可配置多 Key 轮换。安装需 git clone 后 npm install，运行于 Node.js。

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

- 3 种工具负载模式（lite 4 / compact 13 / full 46 个工具）
- 零 API Key 模式（InnerTube IOS/ANDROID/WEB + RSS）与多 Key 池轮换
- OAuth 2.0 PKCE 连接自有频道，读取 Studio 分析并批量管理视频
- SQLite FTS5 BM25 + 向量 RRF 的混合检索（yt_kb 工具）

## 适用场景

- 让 AI 客户端搜索 YouTube 视频、读取字幕与章节
- 为选题研究批量挖掘 Outlier 视频与细分赛道机会
- 创作者通过对话让 AI 代管自有频道的数据分析与 SEO 修改
- 对已绑定频道做评论文本挖掘与受众意图分析

## 场景标签

`数据分析` `RAG` · 领域:效率与自动化

## 证据(README 行号)

> L35: ### 1️⃣ Cấu hình MCP Client ở chế độ Zero-Config (Không cần Token/API Key!)
> L36: Thêm vào `~/.gemini/config/mcp_config.json` (Antigravity), `claude_desktop_config.json` (Claude) hoặc `.cursor/mcp.
> L22: |**Độ nặng Context Schema**|30–40 tool rời rạc tốn ~12,000+ tokens mỗi lượt chat|**3 chế độ trọng lượng (`lite`: 4 

## 星数曲线

```mermaid
xychart-beta
    title "thanhdo1110/CTDO-YTB-MCP 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-24"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-12 3 → 2026-12-24 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `9cbceedafe56` · [字段定义](../../DATASET.md)*
