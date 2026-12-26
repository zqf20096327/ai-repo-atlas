# joenorton/comfyui-mcp-server

⭐ 418 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/joenorton/comfyui-mcp-server) · 个人维护

**让 AI 客户端通过 MCP 调用本地 ComfyUI 生成与迭代图像/音频/视频**

轻量 Python MCP 服务器，将本地运行的 ComfyUI 实例暴露为 MCP 工具，供 Cursor、Claude、n8n 等 AI 客户端以工具调用方式生成图像、音频、视频。提供生成工具（generate_image/generate_song）、迭代工具（regenerate 基于已存工作流参数覆盖重放）、任务管理（轮询/取消/队列状态）、资产管理（元数据、24 小时 TTL）与发布工具（压缩后写入项目 web 目录并更新 manifest）。自定义工作流以 JSON 放入 workflows/ 目录即被自动发现，PARAM_* 占位符暴露参数。资产注册表为会话级，重启后 asset_id 失效。默认仅绑定 localhost。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 工作流 JSON 自动发现，PARAM_* 占位符暴露参数
- regenerate 支持基于 asset_id 的参数覆盖迭代
- 任务轮询、取消与队列状态查询等异步管理工具
- publish_asset 确定性压缩并支持 manifest 更新

## 适用场景

- 在 Cursor/Claude 中通过对话生成并迭代修改图片
- 为网站生成素材并直接发布到项目目录
- 通过自然语言调用自定义 ComfyUI 工作流

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: A lightweight MCP (Model Context Protocol) server that lets AI agents generate and iteratively refine images, audio,
> L95: This is the primary intended usage mode.

## 星数曲线

```mermaid
xychart-beta
    title "joenorton/comfyui-mcp-server 星数(近 11 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-20", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 409 --> 419
    line [411, 412, 410, 411, 412, 413, 414, 415, 416, 418, 418]
```

2026-11-27 411 → 2026-12-26 418（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `7251ecdf5e84` · [字段定义](../../DATASET.md)*
