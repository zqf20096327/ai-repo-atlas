# Forget-C/Jellyfish

⭐ 7,859 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/Forget-C/Jellyfish) · [官网](https://www.jellyfishai.cc/) · 个人维护 · 中文 README

**给短剧创作者的 AI 剧本拆解、分镜与视频生成工作台**

Jellyfish 是一个短剧制作工作台：将章节拆解为场景并可回溯到原文段落，通过共享资产库跨项目复用演员、场景、道具与服装，在分镜画布上把镜头描述与参考图连接到图像模型生成并比较候选帧，用画布助手以自然语言描述修改并在应用前审阅提案，还可在同一对话中以静态帧为首帧生成视频。前端 React+Vite、后端 FastAPI，通过 Docker Compose 本地部署，界面默认中文并支持英文。生成媒体前需先配置模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 剧本拆解：章节拆为场景并追踪源段落
- 分镜画布：镜头描述与参考图连接图像模型生成候选帧
- 共享资产库复用演员/场景/道具/服装
- MCP 集成：外部 MCP 客户端可读取、编辑并运行画布

## 适用场景

- 把小说章节拆成场景并生成分镜帧
- 管理角色与场景参考图保持视觉一致性
- 从生成的静态帧续接生成视频

## 场景标签

`视频生成` `图像生成` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L25: A production workspace for AI short dramas. Divide a chapter into scenes, prepare visual references and generate ca
> L39: 3. **Storyboard canvas.** Connect a shot description and reference images to an image model, then generate and comp
> L41: 5. **Image-to-video chat.** Generate a still and use it as the first frame of a video in the same conversation.

## 星数曲线

```mermaid
xychart-beta
    title "Forget-C/Jellyfish 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 7505 --> 7879
    line [7536, 7540, 7553, 7574, 7594, 7624, 7637, 7646, 7657, 7668, 7681, 7687, 7701, 7709, 7723, 7732, 7741, 7753, 7761, 7772, 7783, 7792, 7802, 7826, 7838, 7848, 7848]
```

2026-12-04 7,536 → 2027-01-02 7,848（+312）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `18c359e07077` · [字段定义](../../DATASET.md)*
