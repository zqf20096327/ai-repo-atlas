# InternLM/Sage-Interaction

⭐ 145 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/InternLM/Sage-Interaction) · 组织维护 · 中文 README

**9B 全双工多模态交互模型：边对话边委托后台任务**

基于 MiniCPM-o 4.5 的 9B 全双工多模态交互模型，可连续感知音频与视频流并实时响应，同时将可延后任务异步委托给后台（OpenAI 兼容 API 后端）执行，完成后将结果并入对话。权重发布于 Hugging Face 与 ModelScope，仓库提供实时语音 Demo 前端与 SFT 训练代码（支持 chat/duplex 两种数据格式）。运行需 Linux、BF16 NVIDIA GPU、Python 3.12 与 CUDA 12.8。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全双工交互：持续感知音视频同时生成回复，支持打断与背景语音
- 任务委托：识别可延后任务，异步后台执行后并入对话
- 流式视频理解与主动响应
- 提供 SFT 训练管线，支持自定义 JSONL 数据

## 适用场景

- 实时语音助手场景中边聊天边处理耗时任务
- 基于直播视频流的事件理解与主动提醒
- 基于自有数据对模型做全双工/对话微调

## 场景标签

`语音 Agent` `多模态` `微调` · 领域:对话与助手

## 证据(README 行号)

> L36: We introduce **Sage-Interaction**, a **9B-parameter omni interaction model** built on **MiniCPM-o 4.5**. It combine
> L83: The real-time voice demo runs Sage-Interaction as the frontend model and connects to an OpenAI-compatible API as th

## 星数曲线

```mermaid
xychart-beta
    title "InternLM/Sage-Interaction 星数(近 22 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-25"]
    y-axis "stars" 26 --> 155
    line [36, 58, 64, 70, 86, 97, 106, 112, 113, 115, 121, 129, 130, 131, 133, 135, 138, 139, 141, 142, 144, 145]
```

2026-11-26 36 → 2026-12-25 145（+109）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `70c83611faa1` · [字段定义](../../DATASET.md)*
