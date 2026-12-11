# HaojingChen/ClipAnyVideo

⭐ 8 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/HaojingChen/ClipAnyVideo) · [官网](https://haojingchen.github.io/ClipAnyVideo/) · 个人维护 · 中文 README

**让编码 agent 按流程替换视频中角色的操作规程**

ClipAnyVideo 是一套由编码 agent 执行的视频重铸（recast）流程：将视频切分为镜头、生成角色设定图与参考帧、调用视频生成模型逐镜头生成、自审结果并对失败片段定向重做。用户一次性批准计划与预算，agent 输出保持原剪辑时间线与原声的成品。生成走云端视频模型（Wan 3.0 经 DashScope 或 OpenAI 兼容 /v1/videos 中转），本地无需 GPU，仅深度 pass 可用本地 GPU 加速。仓库目前仅含项目页与演示，工作流规范与 agent skill 尚未发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 镜头切分→角色设定→参考帧→生成→自审→定向重做的端到端流程
- 保留原剪辑时间线与原声音轨，仅替换人物
- 生成走托管视频模型，本地无需 GPU（深度 pass 可选加速）
- 支持 Wan 3.0 经 DashScope 或任意 OpenAI 兼容 /v1/videos 中转

## 适用场景

- 将自有角色替换进实拍视频并保持运镜与场景不变
- 为跨镜头保持服装与道具一致性的角色替换项目选型
- 在无本地 GPU 的环境下完成视频生成流程

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L25: ClipAnyVideo is a procedure a coding agent follows from start to finish: cut the video into shots, draw character s
> L86: 🔌 **Bring your provider.** Wan 3.0 through Alibaba Cloud DashScope or any OpenAI-compatible `/v1/videos` relay. Job

## 星数曲线

```mermaid
xychart-beta
    title "HaojingChen/ClipAnyVideo 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-11"]
    y-axis "stars" 6 --> 9
    line [7, 8, 8]
```

2026-12-05 7 → 2026-12-11 8（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `c07ad25dd16e` · [字段定义](../../DATASET.md)*
