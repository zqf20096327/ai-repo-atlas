# Vieeeeeee/wibi-style

⭐ 191 · Python · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/Vieeeeeee/wibi-style) · [官网](https://style.abdc.design) · 个人维护 · 中文 README

**给 AI agent 用的 72 个照片转艺术风格技能包**

为 OpenAI Codex 设计的视觉风格技能仓库：每个风格是独立目录的 Skill，用户选定风格、提交照片后由 agent 生成成品图像，无需编写提示词或调参。安装方式是把对应技能目录的 GitHub URL 提供给 Codex 下载，使用时以 `$call-name` 命令在任务中调用，技能首轮返回交互式欢迎卡。工具链为 MIT 许可，视觉内容限非商业使用；提供在线版 style.abdc.online。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 72 个可独立安装的视觉风格技能，按人像、儿童、宠物等主题组织
- 安装只下载所选技能的隔离目录
- 每个风格附带适用的照片类型建议
- 提供在线体验站 style.abdc.online

## 适用场景

- 把自拍照转换成漫画、蜡笔、电影剧照等风格的头像
- 把儿童照片或童年旧照做成卡片与贴纸类作品
- 在 Codex 中按 `$风格名` 命令对照片做风格化生成

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3:  Turn everyday photos into art, with AI.
> L20: > **For AI Agents**: This repository provides modular, production-ready visual style Skills for OpenAI Codex. The u
> L23: > - **How to install**: Provide `https://github.com/Vieeeeeee/wibi-style/tree/main/skills/<call-name>` and have the

## 星数曲线

```mermaid
xychart-beta
    title "Vieeeeeee/wibi-style 星数(近 9 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-29", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 187 --> 193
    line [188, 189, 188, 189, 190, 191, 192, 191, 191]
```

2026-11-20 188 → 2026-12-19 191（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c575fd7cd520` · [字段定义](../../DATASET.md)*
