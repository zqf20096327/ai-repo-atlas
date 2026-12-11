# t0mtaylor/peepshow

⭐ 72 · JavaScript · MIT · 推送 2026-11-25 · [GitHub](https://github.com/t0mtaylor/peepshow) · 个人维护

**把视频/GIF 抽帧加转录喂给 LLM CLI 的工具**

peepshow 是一个 Node CLI，将视频及动图（MP4/MOV/GIF/APNG/WebP）转为带时间轴的静帧序列，并提取音轨与转录文本，供 LLM 以图片形式消费。机制包括：基于 ffmpeg 的镜头切换检测、感知相似度帧去重、按运动信号自适应加密抽帧、默认拼接 contact sheet 以降低 vision token 消耗（--token-budget 上限）。本地转录默认走 PATH 上的 whisper.cpp，也可选云端 API。以 Claude Code 插件形式提供拖拽即用，并自带面向 8+ agent 工具的清单；另有 95 个内置 sink 将 JSON 载荷分发到 SQL、向量库、聊天、wiki 等下游。需 Node ≥22 与 ffmpeg。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 视频/动图转静帧时间轴 + 音轨提取与转录
- 镜头检测、感知去重与自适应抽帧密度
- contact sheet 拼接以按图像面积降低 token 消耗
- 95 个内置 sink 分发 JSON 载荷到多类下游系统

## 适用场景

- 在 Claude Code 里拖入视频让 LLM 回答内容
- 把监控/录屏片段抽帧后交由 agent 分析
- 将带转录的帧载荷存入向量库或笔记工具

## 场景标签

`编码 Agent` `知识库管理` · 领域:编码与开发

## 证据(README 行号)

> L16: > **video → frames → LLM.** Any LLM CLI. Any storage backend. Zero glue code.
> L18: Turn a video — or an animated GIF, APNG, or WebP — into a timeline of still frames plus an extracted audio track an
> L79: - **Ships native agent manifests for 8+ tools.** Claude Code plugin (`.claude-plugin/`), Cursor (`.cursor/rules/`),

## 星数曲线

```mermaid
xychart-beta
    title "t0mtaylor/peepshow 星数(近 4 点)"
    x-axis ["2026-11-12", "2026-11-18", "2026-12-10", "2026-12-11"]
    y-axis "stars" 68 --> 73
    line [69, 70, 72, 72]
```

2026-11-12 69 → 2026-12-11 72（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `26ee9d04bbd6` · [字段定义](../../DATASET.md)*
