# Forget-C/Jellyfish

⭐ 7,624 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/Forget-C/Jellyfish) · [官网](https://www.jellyfishai.cc/) · 个人维护 · 中文 README

**面向短剧创作者的剧本拆解与分镜视频生成工作台**

Jellyfish 是一个 AI 短剧制作工作区，前端 React+Vite、后端 FastAPI。核心流程：将章节拆解为场景并回溯原文，通过共享资产库复用角色、场景、道具、服装以保证一致性，在分镜画布上连接镜头描述、参考图与图像模型生成并对比候选帧，画布助手支持用自然语言修改镜头（应用前可审阅），图生视频在同一对话中以静帧作为视频首帧。提供 MCP 集成，可从外部 MCP 客户端读写和运行自由画布。使用前需配置模型；界面默认中文、支持英文。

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

- 剧本拆解：章节拆为场景并逐场景回溯源文段落
- 共享资产库复用角色、场景、道具、服装，跨项目保持一致性
- 分镜画布连接图像模型生成并对比候选帧，图生视频以静帧为首帧
- MCP 集成：外部客户端可读写并运行自由画布

## 适用场景

- 把小说/剧本章节拆解为分镜并生成候选画面
- 管理角色与场景参考图，保持短剧画面一致性
- 从静帧生成视频片段并迭代调整镜头

## 场景标签

`视频生成` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L25: A production workspace for AI short dramas. Divide a chapter into scenes, prepare visual references and generate ca
> L33: Jellyfish helps short-drama creators turn a script into shots. Split a chapter into scenes, choose visual reference
> L39: 3. **Storyboard canvas.** Connect a shot description and reference images to an image model, then generate and comp

## 星数曲线

```mermaid
xychart-beta
    title "Forget-C/Jellyfish 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 7129 --> 7669
    line [7174, 7179, 7185, 7189, 7197, 7198, 7206, 7231, 7273, 7289, 7293, 7303, 7328, 7351, 7392, 7436, 7458, 7478, 7521, 7536, 7540, 7553, 7574, 7594, 7624, 7624]
```

2026-11-12 7,174 → 2026-12-11 7,624（+450）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `013c6f784ec3` · [字段定义](../../DATASET.md)*
