# haremank/image-prompt-compiler

⭐ 84 · MIT · 推送 2026-12-29 · [GitHub](https://github.com/haremank/image-prompt-compiler) · [官网](https://skills.sh/haremank/nsfw-prompt) · 个人维护 · 中文 README

**给 Agent 的图像提示词编译器：中文需求转多模型英文 Prompt**

以 SKILL.md 格式发布的纯文本提示词编译器与 Agent 工作流，不生成图片、不调用图像生成 API。将中文或简略的视觉需求解析为结构化中间表示（IR），再按 Flux、SDXL、Pony、NovelAI、Wan、Midjourney 等 9+ 模型的提示词方言渲染为英文 Positive/Negative Prompt、参数旁注与五行质量自审清单，支持增量修订。通过 skills.sh 的 npx 命令或 git clone 安装到对应客户端的 skills 目录，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型无关 IR 中间层，切换模型只重渲染方言，支持增量修订
- 9+ 模型方言路由（Flux/SDXL/Pony/NovelAI/Wan/Midjourney 等）
- 中文沟通、英文出词，输出单段可复制提示词与参数旁注
- SKILL.md 精简入口，方言规则拆分 references/ 按需加载节省 token

## 适用场景

- 用中文描述需求，为不同文生图模型批量产出英文提示词
- 把旧 Prompt 在 Flux/SDXL/Pony 等方言间迁移改写
- 在 Claude Code、Codex 等 Agent 中以技能形式按需调用提示词编译

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L12: > **定位说明**：这是一个**纯文本提示词编译器与 Agent 工作流**。它不生成图片、不调用任何图像生成 API，只负责把用户的视觉想法解析为**结构化中间表示（IR）**，再按目标模型的提示词方言渲染为可复制的英文 Pr
> L36: - **9+ 模型方言路由**：内置 Flux、Z-Image / Krea / Qwen-Image、SDXL 写实、Pony、Illustrious / NoobAI、NovelAI、SD1.5、Wan 视频以及 Midjou

## 星数曲线

```mermaid
xychart-beta
    title "haremank/image-prompt-compiler 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 83 --> 85
    line [84, 84]
```

2026-12-31 84 → 2027-01-01 84（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `2de6eb3bdc6d` · [字段定义](../../DATASET.md)*
