# Iseenope/bilibili-mcp-server

⭐ 15 · TypeScript · MIT · 推送 2026-11-20 · [GitHub](https://github.com/Iseenope/bilibili-mcp-server) · 个人维护 · 中文 README

**B站 MCP 服务：让 AI 客户端操作视频/弹幕/评论等 B 站功能**

哔哩哔哩 API 的 Model Context Protocol 封装，以 Node.js 服务形式供 MCP 客户端调用，提供 31 个工具，覆盖评论管理、视频搜索、弹幕字幕读取、用户信息与关注、动态专栏、消息通知、扫码登录及视频/专栏下载等。登录通过浏览器 Cookie 环境变量或扫码完成；对 -352/-403 风控实现了 buvid 指纹自动更换与 WBI 密钥刷新等重试策略。README 提示关注/取关与弹幕发送受 B 站风控监控，需控制频率。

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

- 31 个 MCP 工具覆盖评论、搜索、弹幕、字幕、直播、下载等类别
- 扫码登录工具自动获取并保存 Cookie，另支持 Cookie 刷新
- 内置 -352/-403 风控应对：buvid 自动获取、WBI 密钥刷新、接口降级路径
- 直播截图工具将关键帧返回给具备视觉能力的模型分析

## 适用场景

- 在 Cursor/Claude 等客户端里搜索、查询 B 站视频与字幕
- 让 AI 助手管理自己的评论、关注与消息通知
- 下载 B 站视频或把专栏导出为 Markdown

## 场景标签

`网页抓取` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: B 站的 MCP 服务。提供视频搜索、评论管理、弹幕字幕、用户信息、动态专栏、扫码登录、直播截图视觉分析等功能，共 31 个工具。
> L36: - Node.js 22+
> L169: > `bilibili_live_screenshot` 会把关键帧截图作为图片返回给模型，让具备视觉能力的 AI 分析直播内容。如模型无视觉能力，仅返回文字元数据。

## 星数曲线

```mermaid
xychart-beta
    title "Iseenope/bilibili-mcp-server 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-04", "2026-12-18", "2026-12-30"]
    y-axis "stars" 11 --> 16
    line [12, 13, 15, 15]
```

2026-12-01 12 → 2026-12-30 15（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `97f63985e41d` · [字段定义](../../DATASET.md)*
