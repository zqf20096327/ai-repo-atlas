# Graphenq/all-uncensored-media

⭐ 3 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/Graphenq/all-uncensored-media) · 个人维护

**本地无过滤 AI 媒体生成编排器：按 GPU 选模型并生成 ComfyUI 工作流**

一个零依赖的 Python CLI（umedia.py），扫描 GPU/VRAM/RAM/磁盘后从 16 个开源权重模型目录中匹配用户硬件可运行的组合，覆盖视频、图像、语音克隆、音乐四类媒体，并生成 ComfyUI 工作流与 Hugging Face 下载脚本。提供 --vram/--backend 硬件模拟覆盖、--commercial-only 许可过滤、--json 机器可读输出，以及粘贴到 Claude Code 等 coding agent 的提示模板。定位为消费级用户的本地媒体工作台；其本身不执行推理，而是负责硬件匹配、许可筛选与工作流装配。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令扫描硬件并推荐可运行的模型组合
- 内置 16 个经核验的 Hugging Face/GitHub 模型条目与分档硬件表
- 按模型权重逐个标注许可证与商用可用性（--commercial-only）
- 支持 --json 输出与 Claude Code 等 agent 协作流程

## 适用场景

- 在自己的 GPU 上搭建本地视频/图像/语音/音乐生成环境
- 替代按月付费的云媒体平台并保留文件在本地
- 商用项目需按许可证筛选可用模型权重时

## 场景标签

`图像生成` `视频生成` `语音合成` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L4:  One zero-dependency Python CLI scans your GPU, VRAM, RAM, and disk, picks the strongest open-weight models your har
> L13: `umedia.py` handles hardware matching, license filtering, ComfyUI workflow staging, and Hugging Face download comma
> L117: python umedia.py recommend                             # Best stack across video, image, voice, music

## 星数曲线

```mermaid
xychart-beta
    title "Graphenq/all-uncensored-media 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-29"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-27 3 → 2026-12-29 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a20ff9194792` · [字段定义](../../DATASET.md)*
