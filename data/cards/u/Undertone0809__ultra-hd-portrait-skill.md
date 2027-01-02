# Undertone0809/ultra-hd-portrait-skill

⭐ 44 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Undertone0809/ultra-hd-portrait-skill) · 个人维护 · 中文 README

**供 Claude Code 等 agent 使用的人像超高清修复技能包**

以 SKILL.md 与提示词模块形式分发的 agent skill，用于将人像照片放大至 4K/8K/16K 无损 PNG：按头部/眼睛/服饰等语义分块，每块分配完整原生 4K 生成预算（覆盖率 q≥1.0），Smoothstep 拼合后由本地脚本 scripts/inspect_hd.py 做 1:1 像素切片质检。支持换装保持身份、编辑级人像重绘、三视图设定稿等提示词模板。零第三方 Python 依赖，可在 agent CLI 或网页对话中直接附着使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语义分块区域超采样，每块执行 q≥1.0 覆盖率检查
- 本地 inspect_hd.py 做无压缩 1:1 像素切片与 8 区 QA
- 模块化提示词：修复/换装/人像/重绘/区域 5 类任务骨架
- 提供中英文技术报告文档

## 适用场景

- 把低清老照片修复为高分辨率无损 PNG
- 给同一人物换装且保持面部与体态不变
- 生成商用人像修图或大格式印刷素材
- 审计已有 AI 人像是否存在细节漂移

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L5: An agent skill for Claude Code, OpenAI Codex, Cursor, Gemini CLI, and web image models that breaks past single-pass 
> L64:    └─► 4. 100% Pixel Self-Review   Slice 1:1 native-pixel PNG crops locally via scripts/inspect_hd.py and auto-rewo
> L172: `scripts/inspect_hd.py` requires **Python 3.9+** and **`ffmpeg` / `ffprobe`** in `PATH`, with zero third-party Pyt

## 星数曲线

```mermaid
xychart-beta
    title "Undertone0809/ultra-hd-portrait-skill 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 22 --> 41
    line [23, 40, 40]
```

2026-12-31 23 → 2027-01-02 40（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `18343816e23a` · [字段定义](../../DATASET.md)*
