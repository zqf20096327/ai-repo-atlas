# anwerj/youtube-uploader-mcp

⭐ 75 · Go · MIT · 推送 2026-11-22 · [GitHub](https://github.com/anwerj/youtube-uploader-mcp) · 个人维护

**MCP 服务器：让 AI 客户端直接上传/更新/定时发布 YouTube 视频**

以 MCP 服务器形式接入 Claude Desktop、Cursor、VS Code 等 MCP 客户端，注册 authenticate、upload_video、update_video、list_videos 等 7 个工具，覆盖 OAuth2 认证、多频道 token 自动刷新、视频上传、播放列表/缩略图/字幕/定时发布等上传后配置。安装提供 macOS/Linux/Windows 一键脚本与各平台预编译二进制；上传需自行在 Google Developer Console 创建 OAuth client_secret.json，字幕上传依赖 force-ssl 敏感 scope 并需重新认证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 注册 7 个 MCP 工具：认证、上传、上传后配置、视频列表检索
- OAuth2 本地登录，支持多频道与 token 自动刷新
- 一键安装脚本自动下载服务器并写入 Claude Desktop 配置
- 支持 public/private/unlisted 状态与 RFC3339 定时发布

## 适用场景

- 通过对话让 Claude/Cursor 代为上传和配置 YouTube 视频
- 批量管理已上传视频的缩略图、字幕与可见性
- 为视频安排定时发布时间

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: AI‑powered YouTube uploader—no CLI, no YouTube Studio, and no secrets ever shared with LLMs or third‑party apps and 
> L9: * **Direct Uploads**: Upload videos to YouTube from Claude, Cursor, VS Code, or any other MCP client.
> L81: The MCP server registers the following tools:

## 星数曲线

```mermaid
xychart-beta
    title "anwerj/youtube-uploader-mcp 星数(近 13 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-25", "2026-11-29", "2026-12-01"]
    y-axis "stars" 60 --> 76
    line [61, 62, 63, 61, 66, 67, 68, 70, 71, 72, 73, 75, 75]
```

2026-10-29 61 → 2026-12-01 75（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `fecebd941e49` · [字段定义](../../DATASET.md)*
