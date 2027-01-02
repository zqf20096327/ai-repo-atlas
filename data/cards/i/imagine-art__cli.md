# imagine-art/cli

⭐ 95 · Shell · MIT · 推送 2026-12-30 · [GitHub](https://github.com/imagine-art/cli) · [官网](https://www.imagine.art/mcp/cli) · 组织维护

**面向开发者的终端 AI 图像/视频/音乐生成 CLI 及 MCP 接入工具**

ImagineArt 官方命令行工具，提供两个功能：从终端直接调用图像、视频、音乐生成（队列、进度显示、下载、输出路径打印）；以及把 ImagineArt MCP 服务器写入本机 AI 应用（Claude Code、Cursor、Codex 等）的配置，使其可代为生成。登录一次 ImagineArt 账号即用，渲染消耗账号 credits，支持 --model 选模型、参考图、广告/时装工作室命令与 agent/CI 合同输出。依赖 Node 20+，MIT 许可。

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

- 终端直接生成图像/视频/音乐，支持 -n 批量、--model、参考图（上限 6MB）
- 一条命令将 MCP 服务器写入 10+ AI 应用配置（remote/bridge/manual 三种模式）
- imagine agent 输出面向 AI agent/CI 的合同与自装提示词
- imagine doctor/status 检查服务器、登录状态与 credits 余额

## 适用场景

- 在终端或脚本中批量生成图片、视频和音乐
- 让 Claude Code/Cursor 等 AI 应用直接调用 ImagineArt 生成素材
- 在 CI 或无头环境用 IMAGINE_MCP_TOKEN 调用生成 API

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L20: ImagineArt CLI is the command-line tool for ImagineArt. It does two jobs. It renders images, videos and music strai
> L189: |`image "<prompt>"`|Text-to-image: queue, wait, download. `-n`, `--ratio`, `--model`, `--resolution`, `--quality`,

## 星数曲线

```mermaid
xychart-beta
    title "imagine-art/cli 星数(近 12 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 6 --> 103
    line [14, 21, 22, 29, 35, 63, 71, 79, 89, 94, 95, 95]
```

2026-12-09 14 → 2027-01-02 95（+81）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `56cd8631cfea` · [字段定义](../../DATASET.md)*
