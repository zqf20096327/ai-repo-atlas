# etemcankvrc/AI-Local-Image-Studio

⭐ 5 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/etemcankvrc/AI-Local-Image-Studio) · 个人维护

**本地图像生成与 LoRA 训练一体化的 Windows 桌面应用**

在用户 PC 上本地运行的 AI 图像生成工具，支持 SD 1.5、SDXL、Z-Image-Turbo 与 FLUX.2 [klein] 四种引擎，无需云端与 API key。内置 LoRA 训练与数据集工具：从文件夹/图片/视频构建数据集、Florence-2 自动打标、风格/地点/人脸等分模式训练、内存辅助的低 VRAM 训练。通过本地 Ollama 模型翻译提示词，界面提供英/土/韩/德四种语言。提供 LAN API 服务器兼容 Automatic1111 与 OpenAI Images 接口。仅支持 Windows 10/11，另有付费 PRO 模块。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 SD 1.5 / SDXL / Z-Image-Turbo / FLUX.2 [klein] 四种生成引擎
- 内置 LoRA 训练：视频建数据集、Florence-2 自动打标、Diffusion-DPO 自学习
- 内存辅助训练（block swapping）最低 ≥3.5 GB VRAM 可用
- LAN API 服务器兼容 Automatic1111 与 OpenAI Images 格式

## 适用场景

- 在没有云服务的本地 PC 上生成图像
- 用自己拍摄的照片/视频训练风格或人脸 LoRA
- 在局域网内为 Open WebUI、SillyTavern 等前端提供图像生成接口

## 场景标签

`图像生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L7: **100% local AI image generator with built-in LoRA training.** Generate images with Stable Diffusion 1.5, SDXL, Z-Im
> L17: - **Runs on modest hardware:** Built-in memory guard with GPU, low-VRAM, and CPU profiles. When VRAM runs out, it o

## 星数曲线

```mermaid
xychart-beta
    title "etemcankvrc/AI-Local-Image-Studio 星数(近 4 点)"
    x-axis ["2026-12-06", "2026-12-21", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-06 3 → 2027-01-02 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `e23db98b9a26` · [字段定义](../../DATASET.md)*
