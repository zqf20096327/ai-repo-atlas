# treylom/prompt-engineering-skills

⭐ 196 · JavaScript · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/treylom/prompt-engineering-skills) · 个人维护

**面向 Claude/GPT/Gemini 用户的按模型分策略提示词工程技能库**

以 Agent Skills 开放标准组织的提示词工程技能仓库，提供单一权威整合本、按领域拆分的指南（图像提示、研究/事实核查、幻灯片、专家域预热、Context Engineering）以及 Skills 2.0 分割模块。支持三种安装路径：Claude Code 通过 plugin marketplace 安装、git clone 复制到 ~/.claude/skills 与 commands 目录、GPTs/Gems 通过 export 脚本生成知识文件包上传。注意 GPTs 与 Gems 平台公告的终止/迁移时间线已列出。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按模型分策略：Claude（Opus/Fable/Sonnet/Haiku）、GPT 5.x–6.3、Gemini 4/Nano Banana 各有专属章节
- 遵循 Agent Skills 开放标准，同一仓库可在 Claude Code 与 Codex CLI 使用
- 提供 bash 脚本生成适配 GPTs 20 文件上限的知识文件包
- 覆盖图像/视频提示、研究事实核查、幻灯片、Context Engineering 等领域

## 适用场景

- 在 Claude Code 中按所用模型套用对应的提示策略技能
- 为 Custom GPTs 或 Gemini Gems 配置提示词生成知识库
- 为图像生成模型撰写图片/视频提示词时查阅专用指南

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: Claude Code, ChatGPT GPTs, Gemini Gems에서 함께 쓰는 프롬프트 엔지니어링 스킬 저장소입니다. 모델별 전략, 이미지/동영상, 리서치/팩트체크, 슬라이드, 전문가 도메인 프라이밍, 
> L5: > **운영 구조**: 단일 권원 통합본(`skills/prompt-engineering-guide/references/full.md`) + 영역별 분할 가이드(`skills/*.md`) + Skills 2.
> L16: 스킬이 Agent Skills 오픈 표준을 따르므로 두 플랫폼에서 같은 저장소를 그대로 씁니다.

## 星数曲线

```mermaid
xychart-beta
    title "treylom/prompt-engineering-skills 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-30", "2026-12-31"]
    y-axis "stars" 194 --> 197
    line [195, 196, 196]
```

2026-12-02 195 → 2026-12-31 196（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `c89ef0f4fc92` · [字段定义](../../DATASET.md)*
