# inhabitants/sint-models

⭐ 10 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/inhabitants/sint-models) · [官网](https://huggingface.co/Sapiensinteticos) · 组织维护

**面向 ComfyUI 用户的开源 LoRA/模型目录，一键下载安装**

Sint.fyi 的模型目录仓库：收录运行于 Krea 2、MiniMax H3、Z-Image Turbo、MOSS Image、FLUX.3 Klein 与 MiniMax Music 3 上的开源模型（LoRA 与 checkpoint），覆盖游戏素材、插画、照片、视频与音乐等类别，每个模型标注触发词并给出样例对应的提示词。本体是索引：权重文件托管在 Hugging Face、Civitai 与 ModelScope，仓库提供 `get.py` 脚本按校验和下载并放置到 ComfyUI 对应目录；`models.json` 供 agent 与脚本读取。需 Python 3.8+，无需额外安装依赖。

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

- `get.py` 一条命令下载模型并校验和后放入 ComfyUI 目录
- 每个样例附生成所用 prompt 与 seed
- `models.json` 提供面向 agent 与脚本的机器可读目录
- 文件镜像于 Hugging Face、Civitai 与 ModelScope

## 适用场景

- 给 ComfyUI 快速装好特定风格的 LoRA 并直接用触发词出图
- 按官方 prompt 复现模型页样例效果
- 让 agent 通过 models.json 自动查找并下载模型

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: Open models for Krea 2, MiniMax H3, Z-Image Turbo, MOSS Image, FLUX.3 Klein and MiniMax Music 3. Each one does one j
> L7: The files live on Hugging Face, Civitai and ModelScope. This repo is the map, and `models.json` is the same map for 
> L18: Python 3.8 or newer, nothing to install. LoRAs, the checkpoint and the workflows each go where ComfyUI looks for th

## 星数曲线

```mermaid
xychart-beta
    title "inhabitants/sint-models 星数(近 6 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 4 --> 11
    line [5, 6, 7, 9, 10, 10]
```

2026-12-25 5 → 2027-01-01 10（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `88f84e62bd21` · [字段定义](../../DATASET.md)*
