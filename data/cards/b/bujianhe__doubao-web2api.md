# bujianhe/doubao-web2api

⭐ 3 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/bujianhe/doubao-web2api) · 个人维护 · 中文 README

**把豆包网页版变成 OpenAI 兼容的本地图片/视频生成 API**

用 Playwright 驱动真实 Chrome 操作豆包网页版，将网页免费额度封装为本地 HTTP API、CLI 和 Python 库。核心机制包括：多账号号池（独立 Chrome profile、额度冷却自动切换）、同账号多 tab 并发、图生视频首尾帧上传、可选水印去除（inpaint）。提供 OpenAI 兼容 /v1/images 与异步视频任务接口、MCP Server、管理界面和任务持久化（sqlite3）。不逆向内部接口，改版只需调整页面选择器；未封装文本 chat。README 提示多账号自动化与去水印存在风控及协议风险。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容生图接口与异步视频任务接口，换 base_url 即可接入
- 多账号号池：独立 Chrome profile、额度冷却、登录失效隔离与自动切换
- 同账号多 tab 并发 + 跨账号并行，tabs_per_account/max_parallel 可配
- 提供 MCP Server，可在 Claude Desktop / Cursor 中调用生成工具

## 适用场景

- 用豆包账号的每日免费额度批量生成图片和视频
- 把生图/生视频能力以本地 API 形式接入现有应用
- 管理多个豆包账号的额度与登录状态
- 在 AI 编辑器中通过 MCP 调用图片/视频生成

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **把豆包网页版变成你的本地 API：图片、视频、首尾帧、号池、并发、去水印，全部走网页免费额度。**
> L16: |🌐 **网页 → HTTP / CLI**|OpenAI 兼容生图接口 + 异步视频任务 + CLI + Python 库，换 `base_url` 就能接|

## 星数曲线

```mermaid
xychart-beta
    title "bujianhe/doubao-web2api 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `c7d8c451f673` · [字段定义](../../DATASET.md)*
