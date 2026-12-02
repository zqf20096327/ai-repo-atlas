# a-und-b/ComfyUI_IC-Light-v2_fal

⭐ 44 · Python · MIT · 推送 2026-11-23 · [GitHub](https://github.com/a-und-b/ComfyUI_IC-Light-v2_fal) · 个人维护

**ComfyUI 节点：通过 fal.ai API 调用 IC-Light V2 重打光**

面向 ComfyUI 用户的自定义节点，将 lllyasviel 的 IC-Light V2 模型经 fal.ai API 集成进工作流：上传图片（及可选 mask），按 prompt 生成匹配场景光照的主体图像并返回预览。支持光源方向（initial_latent）、局部重打光（mask）、高分辨率二次处理（hr_fix）、单次 1–4 张输出。模型在 fal.ai 云端运行，无需本地 GPU，但每次请求按图计费。依赖 fal-client、requests、pillow。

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

- 文本描述光照与背景，对主体图重打光
- 可选 mask 限定重打光区域，initial_latent 指定光源方向
- enable_hr_fix 高分辨率二次处理与 num_images 1–4 张批量输出
- 云端推理：无需本地 GPU，仅需 fal.ai API key

## 适用场景

- 把抠出的主体合成到新背景并匹配光照
- 按描述给产品图或人像更换光照氛围
- 无本地大显存时在 ComfyUI 中使用 IC-Light V2

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L15: A cut-out subject pasted onto a new background never looks right: the light on the subject comes from somewhere els
> L21: Running IC-Light V2 locally needs a large GPU and its own model setup. Here it is one node and a fal.ai key. The no

## 星数曲线

```mermaid
xychart-beta
    title "a-und-b/ComfyUI_IC-Light-v2_fal 星数(近 4 点)"
    x-axis ["2026-10-30", "2026-11-01", "2026-11-06", "2026-12-02"]
    y-axis "stars" 43 --> 46
    line [44, 45, 44, 44]
```

2026-10-30 44 → 2026-12-02 44（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `dd946dc31b7c` · [字段定义](../../DATASET.md)*
