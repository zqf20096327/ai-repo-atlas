# AURORAL793/AURORAL-Nostalgia

⭐ 15 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/AURORAL793/AURORAL-Nostalgia) · [官网](https://civitai.com/models/3001800) · 个人维护 · 中文 README

**Krea 2 电影感光影 LoRA：不改构图只改光照**

面向 ComfyUI 用户的 Krea 2 底模 LoRA 权重文件，提供电影感光照与复古胶片颗粒风格，不改变角色与构图。v1.0/v1.1 免费分发，每版含 rank128/64/32/16 四档 SVD 低秩截断文件（872MB–109MB），并同步至 Hugging Face 与 hf-mirror 国内镜像。README 给出节点接法、推荐采样参数（euler/simple、10 步、CFG 1.0）、六段式长段落提示词模板；v1.2 为付费版，经 Civitai/独立站/淘宝等渠道售卖，不在仓库分发。授权允许商用出图与融合改模，禁止转售模型文件。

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

- 每版本提供 4 个 LoRA rank 档位（872MB–109MB），SHA-256 校验对齐
- 同步 Hugging Face 与 hf-mirror 镜像，镜像保留中文文件名
- 附 ComfyUI 节点接法、推荐参数与六段式提示词模板
- 支持动漫、半写实、写实人像，靠提示词切换风格

## 适用场景

- 给 Krea 2 生成的二次元或写实图叠加电影感光照与胶片颗粒
- 低显存设备用 rank32/rank16 档批量出图
- 复现旧版本生成效果时加载 v1.0 存档

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: > **Krea 2 光影增强 LoRA** ｜ 电影感光照 + 复古胶片调 ｜ 无需触发词 ｜ 保留人物与构图
> L66: 1. 把 `.safetensors` 放进 `ComfyUI/models/loras/`（可建子目录，如 `Krea 2专属模型/`），刷新列表。
> L68: 3. 用 **LoraLoaderModelOnly** 一个节点即可（本 LoRA 只含 DiT 权重），`strength_model = 1.0`。

## 星数曲线

```mermaid
xychart-beta
    title "AURORAL793/AURORAL-Nostalgia 星数(近 11 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-29"]
    y-axis "stars" 2 --> 16
    line [3, 5, 6, 7, 8, 9, 10, 11, 14, 15, 15]
```

2026-12-09 3 → 2026-12-29 15（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `9f1e3bbfa57f` · [字段定义](../../DATASET.md)*
