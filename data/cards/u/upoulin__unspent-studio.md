# upoulin/unspent-studio

⭐ 6 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/upoulin/unspent-studio) · 个人维护

**把 Google Colab 算力变成带字幕竖版 AI 短视频的工具**

Unspent Studio 将一个主题转换为 1080x1920 竖版短视频，包含配音、原创图片与片段及逐词字幕。语音与剪辑在本机运行，图片与片段在临时 Colab GPU 上渲染，消耗 Google AI Pro 每月 200 compute units，无需 API key。提供 Web UI、CLI 和 MCP server 三种入口；关键帧需人工批准，渲染可中断续跑，渲染前显示成本估算并设单位上限；连接 Colab 走私有 SSH 隧道，无自身账号与遥测。不支持 Colab 免费层。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 图片/片段在临时 Colab GPU 渲染，配音与剪辑在本机运行，无需 API key
- 关键帧人工批准、成本估算与单位上限、中断后续渲染
- Web UI、命令行与 MCP server 三种使用方式
- 本机配音 6 语言 18 声音及本地声音克隆

## 适用场景

- 把 Google AI Pro 的 Colab 算力批量产出竖版短视频
- 通过 Claude Code 等 AI 助手用一句话发起视频制作
- 逐帧挑选并批准关键帧后导出带字幕的 MP4

## 场景标签

`视频生成` `图像生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L3: Turn the Colab compute units in your Google AI plan into captioned vertical videos.
> L13: Unspent Studio turns a topic into a 1080x1920 short with a voice-over, original pictures and clips, and word-by-wor

## 星数曲线

```mermaid
xychart-beta
    title "upoulin/unspent-studio 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-30 6 → 2026-12-31 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `74cb368b1b55` · [字段定义](../../DATASET.md)*
