# indiser/comfyui-kaggle-setup

⭐ 3 · Jupyter Notebook · 推送 2026-11-14 · [GitHub](https://github.com/indiser/comfyui-kaggle-setup) · 个人维护

**在 Kaggle 免费 T4 GPU 上运行 ComfyUI 生成图像/视频的笔记本集**

提供 4 个 Jupyter 笔记本，在 Kaggle 免费 T4 GPU 上部署并运行 ComfyUI，覆盖文本生成图像、无审查文本编码器版本、图像编辑与文本/图像生成视频四类工作流。笔记本克隆 ComfyUI 与 ComfyUI-Manager，用 aria2c 16 并行连接从 Hugging Face 下载模型，将 models/input/output 符号链接到 /tmp 以绕过 20GB 磁盘限制，并通过 Pinggy SSH 隧道输出公开 HTTPS URL 供浏览器访问。限制：Pinggy 免费隧道 60 分钟过期，Kaggle 会话约 9 小时重置后 /tmp 被清空，需重跑全部单元重新下载模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4 个笔记本分别对应文生图、无审查文生图、图生图、文/图生视频
- 将模型目录符号链接到 /tmp，绕过 Kaggle 20GB 磁盘限制
- aria2c 16 并行连接下载 Hugging Face 模型
- Pinggy 免账号 SSH 隧道暴露公网 HTTPS 访问地址

## 适用场景

- 没有本地 GPU 时在 Kaggle 免费笔记本上用 ComfyUI 出图
- 按附带工作流 JSON 生成 LoRA 风格的动漫图像
- 用 Wan 2.2 从文本或图片生成短视频
- 用 ChronoEdit 按文字描述编辑输入图片

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L1: # ComfyUI on Kaggle — Free GPU Image Generation
> L3: Run ComfyUI (a node-based AI image/video generation UI) entirely inside a free Kaggle notebook using a T4 GPU. No lo
> L44: 1. **Cell 1** — Installs system deps, clones ComfyUI + ComfyUI-Manager, installs Python requirements

## 星数曲线

```mermaid
xychart-beta
    title "indiser/comfyui-kaggle-setup 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `ee10d9dd8611` · [字段定义](../../DATASET.md)*
