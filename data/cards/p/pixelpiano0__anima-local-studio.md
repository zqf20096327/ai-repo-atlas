# pixelpiano0/anima-local-studio

⭐ 15 · Python · 推送 2026-12-08 · [GitHub](https://github.com/pixelpiano0/anima-local-studio) · 个人维护 · 中文 README

**8GB+ NVIDIA 显卡本地用户的动漫生图与 LoRA 训练一体化工作台**

围绕 Anima 动漫模型构建的纯本地 Windows 工作站，通过统一 Web 总控台串联 Pixiv 素材采集、WD14+Qwen3.5-9B 双盲视觉打标与准入复核、三档显存分档的 LoRA 训练/断点续训、提示词库翻译与 ComfyUI 中文工作流生图。以 .bat 脚本一键部署独立 Python 运行时与模型权重，支持国内镜像与断点续传下载；限制为仅支持 NVIDIA CUDA 显卡（不支持 AMD/Intel/CPU），需 Windows 10/11 且 >=16GB 内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 高/低/经济三档显存模式一键热切，8GB 显卡可跑通生图、打标与训练全链路
- WD14 候选特征 + Qwen3.5-9B 盲看原图的双盲打标，过滤画面不可见污染词
- ComfyUI 自带 5 套中文工作流并自动预装，含 VAEDecodeTiled 分块解码与 2x 放大
- Pixiv 画师主页批量下载、自动归档去重，Cookie 经 DPAPI 本机加密

## 适用场景

- 在家用 8GB/11GB 显卡上本地生成 Anima 动漫图并做高清放大
- 从 Pixiv 采集画师作品批量打标，训练专属画风或角色 LoRA
- 训练完成后直接在自带 ComfyUI 工作流中挂载 LoRA 验收出图

## 场景标签

`图像生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L3: 面向 **Anima 动漫大模型** 打造的纯本地、全链路一体化工作站：在一个统一的本地 Web 总控台中，串联 **Pixiv 素材采集归档 → 双盲视觉打标与防污染准入复核 → 8GB / 11GB+ 家用显卡友好的 LoRA 
> L12: > | **显卡 (GPU)** | **NVIDIA CUDA 显卡，物理显存 >= 8 GB**（内置 **经济模式 · 约 6.5 GB**，适配 RTX 3060 Ti / 3070 / 4060 / 4060 Ti 8G
> L135:  - 也可以切到总控台的 **「素材下载器 (8190)」**：输入 Pixiv 画师主页链接或数字 ID → 先点 **「预览下载量」** 查看作品张数与磁盘占用 → 再点 **「开始下载原图」**。素材会自动按 `Anima

## 星数曲线

```mermaid
xychart-beta
    title "pixelpiano0/anima-local-studio 星数(近 7 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-20", "2026-12-23", "2026-12-25"]
    y-axis "stars" 2 --> 16
    line [3, 11, 12, 13, 14, 15, 15]
```

2026-12-09 3 → 2026-12-25 15（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `1a621cb681dc` · [字段定义](../../DATASET.md)*
