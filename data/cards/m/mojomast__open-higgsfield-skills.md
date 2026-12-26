# mojomast/open-higgsfield-skills

⭐ 223 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/mojomast/open-higgsfield-skills) · 个人维护

**让编码 Agent 把一句话变成短片的 38 个 ComfyUI 技能包**

Agent 无关的技能包（SKILL.md + 纯标准库 Python 脚本 + ComfyUI API 格式工作流），教任意编码 Agent（Claude Code、Codex、Cursor 等）扮演摄制组：video-director 技能把一句话创意拆为故事圣经、分镜表、关键帧、视频镜头、配音、音乐与成片，并记录可续跑的 JSON manifest。所有生成走自有 ComfyUI 服务器上的开放权重模型（FLUX Klein、LTX、Qwen-Image-Edit、Wan 等），仓库不含模型权重，共 85 条数据驱动路由。作者自述处于早期社区构建阶段，多数工作流未经端到端 GPU 验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 38 个 Agent Skills + video-director 编排，一句提示产出成片
- 仅开放权重模型，不调用闭源/托管生成 API
- 审批门与重试/GPU 分钟数硬上限的人机协作机制
- 数据驱动路由表（85 条），新增技能只需加一行

## 适用场景

- 在自有 ComfyUI GPU 或 Google Colab 上从一句话生成短片
- 为支持 Agent Skills 的编码 Agent 扩展视频制作能力
- 需要记录每步 prompt、seed、模型与成本的可复现视频流水线

## 场景标签

`视频生成` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L9: `open-higgsfield-skills` is an agent-agnostic pack of **38 Agent Skills** that teaches any coding agent (Claude Code
> L36: - **Open weights only.** No skill calls a closed or hosted generation API. You bring a ComfyUI server (local GPU, G
> L37: - **Agent-agnostic.** Each skill is a plain folder with a `SKILL.md` plus stdlib-only Python scripts and ComfyUI AP

## 星数曲线

```mermaid
xychart-beta
    title "mojomast/open-higgsfield-skills 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 55 --> 238
    line [70, 72, 76, 79, 90, 99, 104, 116, 124, 130, 140, 156, 160, 163, 165, 171, 174, 178, 186, 188, 192, 196, 200, 208, 212, 220, 223]
```

2026-11-27 70 → 2026-12-26 223（+153）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `2bc1adaf0d4d` · [字段定义](../../DATASET.md)*
