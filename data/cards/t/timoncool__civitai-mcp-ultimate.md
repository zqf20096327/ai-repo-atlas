# timoncool/civitai-mcp-ultimate

⭐ 27 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/timoncool/civitai-mcp-ultimate) · [官网](https://pypi.org/project/civitai-mcp-ultimate/) · 个人维护

**让 AI 助手通过 MCP 检索和下载 Civitai 模型资源的服务器**

基于 Python + FastMCP 实现的 MCP 服务器，将 Civitai 公共 REST API v1 封装为 14 个工具，供 AI 助手调用：搜索模型（Meilisearch 文本搜索或 REST 过滤）、浏览带生成参数的热门图片、获取认证下载 URL 及 curl/PowerShell 下载命令（含 ComfyUI 路径映射）、查询创作者与标签、分析趋势。支持 NSFW 分级过滤、图片/视频缓存（24 小时自动清理）、英/俄双语输出、httpx 异步与限流重试。通过 PyPI 安装，需 Civitai API key 以解锁 NSFW 访问与更高速率限制。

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

- 14 个工具覆盖 100% 的 Civitai 公共 REST API v1
- Meilisearch 驱动的模型文本搜索
- 生成 ComfyUI 路径映射的认证下载命令
- 图片/视频缓存自动下载，24 小时自动清理

## 适用场景

- 在 AI 助手里按条件搜索 Civitai 的 Checkpoint 与 LoRA
- 获取热门图片的完整生成参数作为提示词参考
- 为 ComfyUI 生成 LoRA/Checkpoint 的下载命令
- 按基础模型筛选热门模型做趋势分析

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: **The most complete MCP server for Civitai API — search models, browse images with prompts, download LoRAs/Checkpoin
> L10: All from your AI assistant. 14 tools covering 100% of the Civitai public REST API v1.

## 星数曲线

```mermaid
xychart-beta
    title "timoncool/civitai-mcp-ultimate 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-12-20"]
    y-axis "stars" 25 --> 28
    line [26, 27, 27]
```

2026-11-21 26 → 2026-12-20 27（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `342c5477aad4` · [字段定义](../../DATASET.md)*
