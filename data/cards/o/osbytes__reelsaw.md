# osbytes/reelsaw

⭐ 36 · TypeScript · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/osbytes/reelsaw) · [官网](https://reelsaw.com/) · 组织维护

**自托管 AI 剪辑工具：长视频转竖版短视频**

自托管应用：粘贴 YouTube 链接或上传视频后，进行转录、按评分规则筛选亮点并两两排序，通过人脸跟踪与说话人检测重构成 9:16 竖版画面，烧录逐词高亮字幕，并做填充词删除。流水线各阶段为 Postgres 中可断点续跑的检查点任务。Docker Compose 部署，可本地运行（Ollama + Whisper）或接云端供应商，同时作为 MCP server 供 agent 调用。AGPL-3.0，另有同代码的托管版（付费）。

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

- 人脸跟踪、说话人检测、分屏与幻灯片+摄像头布局的自动竖版重构
- 每个阶段为 Postgres 检查点任务，worker 崩溃后从断点恢复
- 全部功能以 MCP 工具暴露，可由 Claude/Cursor/n8n 驱动
- 语言模型与转录模型分开配置，可在管理后台不重启切换

## 适用场景

- 把播客、访谈等长视频自动切成分发的竖版短片
- 在没有外网 API key 的本地环境下用 Ollama + Whisper 跑剪辑流水线
- 通过 MCP 让 Claude Code 或 n8n 自动完成剪辑、编辑与发布
- 多用户托管部署时管理配额、留存与计费

## 场景标签

`视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L11:  Turn long videos into short clips, on your own machine.
> L12:  Paste a YouTube link or upload a video. Reelsaw transcribes it, picks the best moments,
> L13:  reframes them to vertical and burns in captions.

## 星数曲线

```mermaid
xychart-beta
    title "osbytes/reelsaw 星数(近 11 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-14", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-24"]
    y-axis "stars" 25 --> 37
    line [26, 28, 30, 32, 33, 34, 33, 34, 35, 36, 36]
```

2026-11-25 26 → 2026-12-24 36（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ba7f7e8d8638` · [字段定义](../../DATASET.md)*
