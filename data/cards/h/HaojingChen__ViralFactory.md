# HaojingChen/ViralFactory

⭐ 9 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/HaojingChen/ViralFactory) · [官网](https://haojingchen.github.io/ViralFactory/) · 个人维护 · 中文 README

**让编码 Agent 按流程做视频角色换装的工作流与技能包**

ViralFactory 提供一套由编码 Agent 执行的角色换装（recasting）流程：切分镜头、绘制角色设定图与参考帧、调用视频生成模型逐镜头生成、自我审查并对失败片段定向重做。用户一次性确认计划与预算，Agent 产出保持原时间轴与原声的成片。以 Agent Skills 目录形式分发，README 声明为早期版本，部分模型的说明仅来自厂商文档而非实际运行验证。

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

- 镜头切分→角色设定图→参考帧→生成→自审→重做的端到端流程
- 支持 Wan 3.0（DashScope）及任意 OpenAI 兼容 /v1/videos 中转
- 一次确认计划与预算，失败片段定向重做并保留每个版本
- 保留原片剪辑、时间轴与音轨，仅替换角色

## 适用场景

- 把一段实拍视频中的角色换成自己拥有版权的角色
- 对歌舞、访谈、动画片段做多镜头批量角色替换
- 在保留原声与剪辑节奏的前提下生成再创作视频

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L25: The first workflow in ViralFactory is character recasting, a procedure a coding agent follows from start to finish:
> L91: 🔌 **Bring your provider.** Wan 3.0 through Alibaba Cloud DashScope or any OpenAI-compatible `/v1/videos` relay. Job
> L104: - [x] MiniMax H3 run locally (ComfyUI), whole films end to end

## 星数曲线

```mermaid
xychart-beta
    title "HaojingChen/ViralFactory 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-25", "2026-12-26"]
    y-axis "stars" 7 --> 10
    line [8, 9, 9]
```

2026-12-12 8 → 2026-12-26 9（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `7c1d9267fa48` · [字段定义](../../DATASET.md)*
