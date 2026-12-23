# rakshazi/krea2-prompting

⭐ 183 · Python · NOASSERTION · 推送 2026-11-30 · [GitHub](https://github.com/rakshazi/krea2-prompting) · [官网](https://rakshazi.me/blog/krea2-prompting-skill/) · 个人维护

**面向 agent 的 Krea 2 Turbo 提示词与 ComfyUI 出图技能包**

以 Agent Skills 规范组织的参考库与脚本集：提供 Krea 2 Turbo 的提示词写法、289 个风格名、30 个姿态块、ComfyUI 安装与渲染指南，agent 可据此走完从空机器到出图的文件下载、服务检查、提示、渲染四步流程。脚本基于 stdlib Python 与 Pillow，通过 API 图提交渲染并下载结果；每条 tested 声明来自作者的本地实跑记录。仓库不附带模型权重，需用户自备 ComfyUI 服务器与显卡，成人内容文件标注 18+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 包含提示词、289 风格名、30 姿态块、负面词族等参考文件，按需加载
- 附 render.py/inpaint.py 等脚本，可通过 ComfyUI API 完成渲染与回读
- 支持 Claude Code 与任意加载 SKILL.md 的运行时安装
- 提供 examples/ 中通用提示与技能提示的双渲染对比

## 适用场景

- 让 agent 一步完成 ComfyUI 环境安装、模型下载到出图
- 为 Krea 2 Turbo 编写可控的摄影/光影/材质类提示词
- 基于参考图反推提示词并保持角色一致性
- 批量渲染场景、种子扫描与遮罩编辑

## 场景标签

`提示工程` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L9: This repo is the result. It is an agent skill for Krea 2 Turbo in ComfyUI: prompts, settings, pose blocks, style nam
> L110: Any runtime that loads `SKILL.md` folders works. Drop the folder in, restart the session, done. You've installed h
> L112: The frontmatter follows the Agent Skills spec: `name`, `description`, `license`, `compatibility`, and a `metadata`

## 星数曲线

```mermaid
xychart-beta
    title "rakshazi/krea2-prompting 星数(近 23 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 70 --> 193
    line [80, 120, 134, 136, 140, 151, 154, 159, 161, 163, 164, 165, 168, 170, 173, 174, 175, 177, 179, 181, 182, 183, 183]
```

2026-11-24 80 → 2026-12-23 183（+103）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `ecba3b2db473` · [字段定义](../../DATASET.md)*
