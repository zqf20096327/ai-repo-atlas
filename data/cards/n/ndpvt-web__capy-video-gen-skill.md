# ndpvt-web/capy-video-gen-skill

⭐ 10 · Python · MIT · 推送 2026-03-20 · [GitHub](https://github.com/ndpvt-web/capy-video-gen-skill) · 个人维护

**面向 HappyCapy 网关的多镜头 AI 视频生成技能，保持角色面部一致**

以 Python 脚本形式提供的视频生成流水线：从剧本或简短想法出发，经角色提取、参考人像生成、分镜设计、关键帧生成、视频片段生成、FFmpeg 拼接共 7 个阶段产出完整视频。核心机制是两阶段方法——先用 Gemini 生成身份准确的首帧，再将首帧作为锚点交给 Veo/Sora 生成视频，以降低跨镜头面部漂移。README 记录了 300 次自动化实验（用 DeepFace/VGG-Face 测量）及 6 个假设的验证过程，并声明 100% 验证率与 85% 通过率。运行需 Python 3.12+、uv 与 AI_GATEWAY_API_KEY。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 阶段流水线：角色提取→人像→分镜→首帧→视频→拼接
- 两阶段 image-then-video 方法锚定角色面部身份
- 提供 Script-to-Video 与 Idea-to-Video 两种入口
- README 记录 300 次实验及失败方法清单

## 适用场景

- 从剧本文本生成多镜头一致角色的视频
- 从简短创意经 LLM 编剧代理生成视频
- 复现或研究多镜头生成中的面部一致性问题

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L13: Generate complete multi-shot videos from a script or a brief idea. The pipeline extracts characters, generates cons
> L15: Built for the HappyCapy AI Gateway. Works with Gemini, Veo, Sora, and any OpenAI-compatible model.
> L49: > **Key innovation:** The two-stage image-then-video approach (Stage 5 + 6) locks face identity by generating an ac

## 星数曲线

```mermaid
xychart-beta
    title "ndpvt-web/capy-video-gen-skill 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `4418e8867cea` · [字段定义](../../DATASET.md)*
