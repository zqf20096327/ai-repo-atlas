# niobium617/prompt-reverse-engineer-skill

⭐ 19 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/niobium617/prompt-reverse-engineer-skill) · 个人维护 · 中文 README

**给创作者把视频/图片/文案反推成各模型格式提示词的 Agent 技能**

以 Agent 技能形式安装到 Codex、Claude Code、Cursor、DeepSeek Harness、豆包等宿主，从文本、图片、视频、剧本、已有 Prompt 与 ComfyUI 工作流 JSON 中提取创作要素，生成可编辑提示词、镜头卡与分镜脚本。脚本层做本地确定性计算（切分、主色、EXIF、节点解析），语义判断归宿主 Agent，脚本不可用时降级为纯指令模式仍可运行。输出自动适配 16 种目标模型格式并附六维评分。提供发布包 SHA-256 校验、隔离试装与回滚流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 16 种目标模型格式输出（图像 8 / 文本 2 / 视频 6），默认出 MJ + GPT/Claude 双版本
- 视频反推拆成镜头卡，跨模型沿用分镜，diff/accept 保护镜头核对防误改
- ComfyUI 工作流只读解析，输出逐节点兼容报告，不生成可导入工作流、不调用平台 API
- 脚本层本地确定性信号 + Agent 语义判断双层架构，豆包纯文本模式无依赖降级可用

## 适用场景

- 把广告或短视频反推成 Seedance/Kling 分镜提示词，换模型时只改返修镜头
- 从产品图提取构图光影，生成 Midjourney、SD、FLUX 等多版本提示词
- 迁移 ComfyUI 工作流前先核对其余平台会丢失哪些节点
- 把文案逆向成可复用的复刻 Prompt 与优化模板

## 场景标签

`提示工程` `图像生成` `视频生成` · 领域:Agent 开发

## 证据(README 行号)

> L7: **把视频拆成镜头卡，换模型时沿用分镜，只改需要返修的镜头。** 也可以从图片、文案和剧本提取创作要素，生成可编辑的提示词，或检查 ComfyUI 工作流迁移时会丢失哪些节点。
> L9: 支持 Claude Code、Cursor、Codex、DeepSeek Harness 和豆包。提供 16 种目标模型格式。反推结果是一份可修改的创作方案，无法确定原作者使用的提示词。
> L125: **脚本只做「本地可计算」的事，语义判断归 Agent**——因此脚本不可用时（如豆包纯文本模式）技能仍可完整运行，仅缺少量化信号（降级路径已内置于 SKILL.md）。

## 星数曲线

```mermaid
xychart-beta
    title "niobium617/prompt-reverse-engineer-skill 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-09", "2026-12-15", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 14 --> 20
    line [15, 16, 17, 18, 19, 19]
```

2026-12-02 15 → 2027-01-01 19（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `2474bf20225b` · [字段定义](../../DATASET.md)*
