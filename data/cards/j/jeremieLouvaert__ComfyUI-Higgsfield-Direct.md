# jeremieLouvaert/ComfyUI-Higgsfield-Direct

⭐ 15 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/jeremieLouvaert/ComfyUI-Higgsfield-Direct) · 个人维护

**ComfyUI 节点包：自有 API key 直连 Higgsfield 生成图像与视频**

面向 ComfyUI 用户的自定义节点包，通过四个节点接入 Higgsfield API：文生图（Soul、Seedream 4、Reve）、图像编辑（Seedream 4 Edit）、图生视频（Kling 2.1、Seedance、DOP）与模型信息查询。调用用户自己的 Higgsfield API key，按生成次数计费；支持参考图、分辨率 1K-4K、多种宽高比预设；生成结果自动下载保存到 output/higgsfield/ 目录，避免服务端 URL 7 天后失效。需已有 ComfyUI 环境，通过 git clone 安装并配置 API key 凭证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4 个节点覆盖文生图、图像编辑、图生视频与模型信息查询
- 多模型切换：Soul、Seedream 4、Reve、Seedance、Kling、DOP
- 生成结果自动下载保存到本地 output/higgsfield/ 目录
- 凭证支持节点输入、环境变量、密钥文件三种优先级方式

## 适用场景

- 在 ComfyUI 工作流中直接调用 Higgsfield 托管的图像与视频模型
- 用参考图保持风格或角色一致性生成图片
- 把源图转换为 5/10/15 秒视频片段并接入 VIDEO 节点

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: **Direct Higgsfield API integration for ComfyUI**, providing direct access to curated Higgsfield image and video mod
> L13: |**Higgsfield Text-to-Image**|Generate images from text prompts (Soul, Seedream 4, Reve)|
> L15: |**Higgsfield Image-to-Video**|Convert images to video (Kling 2.1, Seedance, DOP), returns a native ComfyUI `VIDEO`

## 星数曲线

```mermaid
xychart-beta
    title "jeremieLouvaert/ComfyUI-Higgsfield-Direct 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-12", "2027-01-01"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-03 14 → 2027-01-01 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `b06be4a79033` · [字段定义](../../DATASET.md)*
