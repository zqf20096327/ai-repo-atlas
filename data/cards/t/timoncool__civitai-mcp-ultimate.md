# timoncool/civitai-mcp-ultimate

⭐ 28 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/timoncool/civitai-mcp-ultimate) · [官网](https://pypi.org/project/civitai-mcp-ultimate/) · 个人维护

**面向 AI 助手的 Civitai API MCP 服务器：搜索、浏览与下载模型**

基于 Python + FastMCP 实现的 MCP 服务器，将 Civitai 公共 REST API v1 封装为 14 个工具，供 Claude Code / Claude Desktop 等 MCP 客户端调用。功能覆盖模型搜索（Meilisearch 文本检索或 REST 过滤）、图片浏览与生成参数获取、创作者与标签查询、下载 URL 与 curl/PowerShell 命令生成（含 ComfyUI 路径映射）。带图片/视频预览缓存（24h 清理）、NSFW 分级过滤、EN/RU 双语输出、httpx 异步与限流重试。API key 非必需但影响 NSFW 访问与速率上限。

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

- 14 个工具覆盖 Civitai 公共 REST API v1
- Meilisearch 驱动的文本搜索与 40+ 基础模型过滤器
- 下载命令生成并自动映射 ComfyUI 模型路径
- EN/RU 双语输出与 NSFW 分级过滤

## 适用场景

- 在 AI 助手里按基础模型、类型、标签检索 Civitai 模型
- 获取热门图片的完整生成参数以复现提示词
- 生成带鉴权的 LoRA/Checkpoint 下载命令并放入 ComfyUI 目录

## 场景标签

 · 领域:AI 生态/模型资源工具

## 证据(README 行号)

> L10: All from your AI assistant. 14 tools covering 100% of the Civitai public REST API v1.
> L24: - **14 tools** covering 100% of the Civitai public REST API v1

## 星数曲线

```mermaid
xychart-beta
    title "timoncool/civitai-mcp-ultimate 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-21", "2026-12-26"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-11-27 27 → 2026-12-26 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `8db21ffe04e8` · [字段定义](../../DATASET.md)*
