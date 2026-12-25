# Forget-C/Jellyfish

⭐ 7,772 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/Forget-C/Jellyfish) · [官网](https://www.jellyfishai.cc/) · 个人维护 · 中文 README

**给短剧创作者的 AI 工作台：剧本拆解、分镜与视频生成**

面向 AI 短剧制作的开源工作台，前端 React+Vite、后端 FastAPI。核心流程：将章节拆解为场景并回溯原文，从共享素材库复用角色、场景、道具与服装作为视觉参考，在分镜画布上连接镜头描述与图像模型生成并比较候选帧；画布助手支持用自然语言描述修改并在应用前预审；同一对话中可将生成的静帧作为首帧交给视频模型生成视频；另提供 Canvas MCP 接口供外部客户端读取、编辑与运行画布。部署通过 Git 克隆加 Docker Compose，生成媒体前需先配置模型。界面默认中文并支持英文。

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

- 章节拆解为场景并逐场景回溯源文本段落
- 分镜画布连接镜头描述、参考图与模型卡生成候选帧
- 图生视频：静帧作为首帧在同一对话中生成视频
- Canvas MCP 集成，外部 MCP 客户端可操作画布

## 适用场景

- 把小说章节拆成分镜并逐镜头生成画面
- 跨项目复用角色、场景、道具保持视觉一致
- 从静帧续生成短剧视频镜头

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
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 7284 --> 7816
    line [7328, 7351, 7392, 7436, 7458, 7478, 7521, 7536, 7540, 7553, 7574, 7594, 7624, 7637, 7646, 7657, 7668, 7681, 7687, 7701, 7709, 7723, 7732, 7741, 7753, 7761, 7772]
```

2026-11-26 7,328 → 2026-12-25 7,772（+444）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `b34115335b85` · [字段定义](../../DATASET.md)*
