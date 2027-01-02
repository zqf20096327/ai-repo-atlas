# AURORAL793/AURORAL-Nostalgia

⭐ 18 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/AURORAL793/AURORAL-Nostalgia) · [官网](https://civitai.com/models/3001800) · 个人维护 · 中文 README

**面向 Krea 2 出图的风格 LoRA：加电影感光影与胶片调**

一个作用于 Krea 2 底模的 LoRA 权重文件分发仓库，提供 v1.0/v1.1/v1.3（免费）与 v1.2（付费）多个版本，每版含 rank128/64/32/16 四档 safetensors 文件（872MB 至 109MB，SVD 低秩截断）。挂载后改变画面光照与色调，不改变角色与构图，无需触发词。README 给出 ComfyUI 放置路径、底模/编码器/VAE 配置、采样参数与六段式提示词模板，并提供 SHA-256 校验、HF 镜像与 B 站视频教程。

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

- 每版本 4 个 rank 档位（128/64/32/16），SVD 低秩截断，单文件加载
- 无需触发词，长段落提示词驱动，动漫与写实双风格
- 文件同步至 GitHub Release 与 Hugging Face（含 hf-mirror 中文原名镜像）
- 提供同种子版本对照图、校验和文档与视频教程

## 适用场景

- 在 ComfyUI 里给 Krea 2 出图加电影感光照与胶片颗粒
- 低显存环境用 rank32/rank16 档批量出图或起草稿
- 复现旧版本 LoRA 生成的历史图片

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: > **Krea 2 光影增强 LoRA** ｜ 电影感光照 + 复古胶片调 ｜ 无需触发词 ｜ 保留人物与构图
> L76: 1. 把 `.safetensors` 放进 `ComfyUI/models/loras/`（可建子目录，如 `Krea 2专属模型/`），刷新列表。
> L78: 3. 用 **LoraLoaderModelOnly** 一个节点即可（本 LoRA 只含 DiT 权重），`strength_model = 1.0`。

## 星数曲线

```mermaid
xychart-beta
    title "AURORAL793/AURORAL-Nostalgia 星数(近 12 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 17
    line [3, 5, 6, 7, 8, 9, 10, 11, 14, 15, 16, 16]
```

2026-12-09 3 → 2027-01-02 16（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `843d74c5fcef` · [字段定义](../../DATASET.md)*
