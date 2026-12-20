# treylom/prompt-engineering-skills

⭐ 195 · JavaScript · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/treylom/prompt-engineering-skills) · 个人维护

**面向 Claude Code/GPTs/Gemini 用户的提示词工程技能库**

以 Agent Skills 标准组织的提示词工程技能仓库，同时提供单一权威整合本、按领域拆分的指南文件与 Skills 2.0 分割模块。内容覆盖按模型（GPT 5.x–6.3、Claude Opus/Fable/Sonnet/Haiku、Gemini 4 等）的提示策略，以及图像、研究/事实核查、幻灯片、专家领域引导、Context Engineering 等专题。支持通过 Claude Code 插件市场安装，或用 git clone 复制到技能目录；GPTs/Gems 需用导出脚本生成知识文件包后上传。README 记录了 Custom GPTs 与 Gemini Gems 的官方服务终止日期，说明相关说明文件仅作兼容与迁移用途。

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

- 按模型分节的提示策略：GPT、Claude、Gemini 多版本
- 覆盖图像提示、研究/事实核查、幻灯片、Context Engineering 等专题
- 遵循 Agent Skills 开放标准，Claude Code 与 Codex CLI 可共用同一仓库
- 提供 export-knowledge.sh 生成 10 个文件的 GPTs/Gems 上传包

## 适用场景

- 在 Claude Code 中安装技能以按目标模型优化提示词
- 为自定义 GPT 或 Gemini Gem 配置提示工程知识文件
- 查找图像生成、事实核查、PPT 等场景的提示模板

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: Claude Code, ChatGPT GPTs, Gemini Gems에서 함께 쓰는 프롬프트 엔지니어링 스킬 저장소입니다. 모델별 전략, 이미지/동영상, 리서치/팩트체크, 슬라이드, 전문가 도메인 프라이밍, 
> L5: > **운영 구조**: 단일 권원 통합본(`skills/prompt-engineering-guide/references/full.md`) + 영역별 분할 가이드(`skills/*.md`) + Skills 2.

## 星数曲线

```mermaid
xychart-beta
    title "treylom/prompt-engineering-skills 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-28", "2026-11-30", "2026-12-20"]
    y-axis "stars" 192 --> 196
    line [194, 193, 194, 195, 195]
```

2026-11-21 194 → 2026-12-20 195（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `57cac91ca6a2` · [字段定义](../../DATASET.md)*
