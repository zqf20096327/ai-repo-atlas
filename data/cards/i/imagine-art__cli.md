# imagine-art/cli

⭐ 21 · Shell · MIT · 推送 2026-12-09 · [GitHub](https://github.com/imagine-art/cli) · [官网](https://www.imagine.art/mcp/cli?ref=github-cli) · 组织维护

**终端内生成图像/视频/音乐的 ImagineArt CLI，一键配置 MCP**

ImagineArt 官方命令行工具：通过 imagine image/video/music/ad/fashion 命令从终端排队渲染图像、视频、音乐及广告和时尚素材，显示进度、下载结果并打印路径，支持参考图（≤6MB）、批量 -n、--dry-run 预览与工作区计费选择。账号登录后按账户 credits 计费。另一功能是 detect 本机 AI 应用并自动写入 MCP 服务器配置，支持 remote/bridge/manual 三种模式，覆盖 Claude Code、Cursor、Codex、VS Code、Gemini CLI 等十余个客户端，并提供 imagine agent 供 Agent/CI 调用。需 Node 20+，CLI 源码未公开，仅 npm 包受 MIT 许可。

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

- 终端内文本生成图像、视频、音乐及广告/时尚素材
- 自动将 MCP 服务器配置写入十余个 AI 应用（remote/bridge/manual 模式）
- imagine agent 输出供 AI Agent 或 CI 使用调用契约
- 参考图支持本地文件或 URL，单文件上限 6MB

## 适用场景

- 在 shell 脚本或管道中批量生成图片并处理输出文件
- 为 Claude Code、Cursor 等客户端一键接入 ImagineArt 生成能力
- CI 或 Agent 流程中通过 token 与 agent 契约调用生成命令

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L14: ImagineArt CLI is the command-line tool for ImagineArt. It does two jobs. It renders images, videos and music strai
> L158: |`image "<prompt>"`|Text-to-image: queue, wait, download. `-n`, `--ratio`, `--model`, `--resolution`, `--quality`,
> L132: `imagine install` detects the AI apps on your machine and adds the ImagineArt MCP server to each. Name apps to pic

## 星数曲线

```mermaid
xychart-beta
    title "imagine-art/cli 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 13 --> 22
    line [14, 21, 21]
```

2026-12-09 14 → 2026-12-11 21（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `9d85a47e3672` · [字段定义](../../DATASET.md)*
