# pddamq/ReelFlow

⭐ 136 · Python · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/pddamq/ReelFlow) · 个人维护 · 中文 README

**给内容创作者的抖音官方 CLI 可视化工作台与本地 AI 短视频工厂**

将字节跳动官方 douyin-open-cli 封装为 Vue 3 本地图形工作台，提供扫码登录、逐字稿提取、评论管理、写操作 --dry-run 安全预览等 CLI 增强功能；结合 LLM 做爆款脚本拆解与重写，用 FFmpeg 做直播 9:16 高光切片，并经 OpenAPI 或 Playwright 向 6 个平台分发。数据、凭据与 SQLite 均留在本地。提供 11 个 MCP 工具供 Claude Desktop、Cursor 等 agent 客户端调用。需 Python 3.10+、Node.js 20+、FFmpeg，用户需自行遵守平台条款。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 封装官方 douyin-open-cli：扫码登录、逐字稿提取、写操作默认 --dry-run 安全模式
- 逐字稿接 LLM（DeepSeek/Qwen/OpenAI/本地 Ollama）生成爆款拆解与 3 个改写脚本
- FFmpeg 工作室：直播捕获、弹幕峰值检测、9:16 竖屏切片
- 11 个原生 MCP 工具，可接入 Claude Desktop / Cursor / Windsurf / Dify / n8n

## 适用场景

- 为抖音个人号做零终端操作的扫码发布与内容管理
- 把直播录像自动切成 9:16 高光竖屏短片
- 用逐字稿驱动 AI 拆解爆款脚本并生成改写版本
- 通过 MCP 把抖音 CLI 能力接入 Claude/Cursor 工作流

## 场景标签

`浏览器自动化` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L23: **ReelFlow wraps the official `douyin-open-cli` inside a modern dark Vue 3 studio + FFmpeg/LLM pipeline + 11-tool M
> L25: - **Full Content Creation Loop**: Official transcript → DeepSeek / Qwen / OpenAI / local Ollama **Golden 3s Viral D

## 星数曲线

```mermaid
xychart-beta
    title "pddamq/ReelFlow 星数(近 14 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30"]
    y-axis "stars" 28 --> 145
    line [37, 64, 105, 124, 126, 128, 129, 130, 132, 133, 134, 135, 136, 136]
```

2026-12-05 37 → 2026-12-30 136（+99）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `e41b5119be19` · [字段定义](../../DATASET.md)*
