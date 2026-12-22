# imagine-art/cli

⭐ 29 · Shell · MIT · 推送 2026-12-21 · [GitHub](https://github.com/imagine-art/cli) · [官网](https://www.imagine.art/mcp/cli) · 组织维护

**给终端用户与 MCP 客户端的图像/视频/音乐生成 CLI**

ImagineArt 官方命令行工具，两个功能：从终端提交提示词生成图像、视频、音乐（含广告、时尚摄影工作流），以及一条命令把 ImagineArt 的 MCP 服务器写入 Claude Code、Cursor、Codex 等应用的配置。登录走浏览器授权，无密钥复制；渲染消耗 ImagineArt 账户积分。通过 npm 发布，需 Node 20+；仓库只含文档与安装器，CLI 源码未公开，MIT 覆盖已发布的 npm 包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 终端内生成图像、视频、音乐并下载到本地文件
- 一条命令将 MCP 服务器配置写入 10 余种 AI 应用
- 支持参考图（本地文件或 URL，单文件上限 6 MB）
- 面向 agent/CI 的机器可读契约与自动安装引导

## 适用场景

- 在终端和脚本里批量生成图片、视频和音乐素材
- 让 Claude Code/Cursor 等 AI 应用直接调用 ImagineArt 生成
- 在 CI 中用环境变量 token 无界面调用生成命令

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L6: The official **ImagineArt CLI**: an AI image generator, text-to-video and text-to-music tool for your terminal: make
> L16: ImagineArt CLI is the command-line tool for ImagineArt. It does two jobs. It renders images, videos and music strai
> L160: |`image "<prompt>"`|Text-to-image: queue, wait, download. `-n`, `--ratio`, `--model`, `--resolution`, `--quality`,

## 星数曲线

```mermaid
xychart-beta
    title "imagine-art/cli 星数(近 4 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-21", "2026-12-22"]
    y-axis "stars" 13 --> 30
    line [14, 21, 22, 29]
```

2026-12-09 14 → 2026-12-22 29（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `3e39957fef8b` · [字段定义](../../DATASET.md)*
