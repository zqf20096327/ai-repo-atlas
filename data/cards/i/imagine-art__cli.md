# imagine-art/cli

⭐ 35 · Shell · MIT · 推送 2026-12-22 · [GitHub](https://github.com/imagine-art/cli) · [官网](https://www.imagine.art/mcp/cli) · 组织维护

**终端内调用 ImagineArt 生成图像、视频与音乐的 CLI，并一键配置 MCP**

ImagineArt 官方命令行工具，提供两类功能：在终端通过 image/video/music/ad/fashion 等命令将提示词渲染为图像、视频、音乐并下载输出；以及把 ImagineArt MCP 服务器自动写入本机 AI 应用（Claude Code、Cursor、Codex 等 10 余种）的配置，支持 remote/bridge/manual 三种接入模式。需 Node 20+，npm/Homebrew/安装脚本安装，登录 ImagineArt 账号按 credits 计费；CLI 源码未公开，MIT 仅覆盖发布的 npm 包。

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

- image/video/music/ad/fashion 命令行生成，队列、进度、下载、路径输出一条龙
- imagine install 自动检测本机 AI 应用并写入 MCP 配置，支持 remote/bridge/manual 模式
- imagine agent 输出供 AI agent 或 CI 使用的调用契约与 setup 提示词
- 支持 --model 选择图像/视频模型，--dry-run 预估调用不消耗 credits

## 适用场景

- 在终端或脚本/CI 中批量生成图像与视频素材
- 为 Claude Code、Cursor 等 AI 应用接入 ImagineArt 的 MCP 生成能力
- 通过 AI agent 自动化完成图片、广告、视频制作流程

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L20: ImagineArt CLI is the command-line tool for ImagineArt. It does two jobs. It renders images, videos and music strai
> L3: The ImagineArt CLI turning a prompt into an image: imagine image queues the render, shows progress, saves the PNG an
> L155: `imagine install` detects the AI apps on your machine and adds the ImagineArt MCP server to each. Name apps to pic

## 星数曲线

```mermaid
xychart-beta
    title "imagine-art/cli 星数(近 5 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 12 --> 37
    line [14, 21, 22, 29, 35]
```

2026-12-09 14 → 2026-12-23 35（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `bfd3459f1449` · [字段定义](../../DATASET.md)*
