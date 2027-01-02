# osbytes/reelsaw

⭐ 38 · TypeScript · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/osbytes/reelsaw) · [官网](https://reelsaw.com/) · 组织维护

**自托管的 AI 视频剪辑工具：长视频转竖屏短片**

自托管的长视频转短视频工具：粘贴 YouTube 链接或上传视频后，系统转写内容、按评分规则挑选片段并两两排序，通过人脸追踪重新构图输出 9:16 竖屏短片并烧录逐词字幕。管线为 Postgres 检查点式任务队列，worker 崩溃后从断点恢复。可用 Docker Compose 全本地运行（Ollama + Whisper），也可接云端 AI 厂商；每个功能都是 MCP 工具，供 Claude、Cursor、n8n 等 agent 调用。AGPL-3.0 许可，官方另有同代码托管版本（免费额度+付费档）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 人脸追踪与说话人检测的自动竖屏重构图（split/face/stack/fit 布局）
- 全管线 Postgres 检查点任务队列，worker 崩溃后断点续跑
- 可全本地运行：Docker Compose + Ollama + Whisper，无需 API key
- 所有功能以 MCP 工具暴露，支持 Claude Code/Cursor/n8n 调用

## 适用场景

- 把播客、长视频自动剪成多条竖屏短片发布到 TikTok/Instagram
- 在自己的机器上离线处理视频，不经云端厂商
- 通过 Claude 或 n8n 自动化剪辑、编辑与发布流程
- 自建多用户托管实例（配额、计费、社交发布）

## 场景标签

`视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L11:  Turn long videos into short clips, on your own machine.
> L27: - **Runs on your machine.** Docker Compose, fully local with Ollama and Whisper, or any cloud AI vendor. No API key
> L31: - **Agent-ready.** Every feature is an MCP tool, so Claude, Cursor or n8n can clip, edit and post for you. MCP

## 星数曲线

```mermaid
xychart-beta
    title "osbytes/reelsaw 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-14", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 29 --> 39
    line [30, 32, 33, 34, 33, 34, 35, 36, 37, 38, 38]
```

2026-12-03 30 → 2027-01-02 38（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `00d3d72aaba3` · [字段定义](../../DATASET.md)*
