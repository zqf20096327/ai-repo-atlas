# emersonsorrel/hentai-pipeline

⭐ 12 · Python · MIT · 推送 2026-09-08 · [GitHub](https://github.com/emersonsorrel/hentai-pipeline) · 个人维护

**NSFW 动漫图像自动生成管线：图源抓取+视觉LLM打标+ComfyUI 出图**

以循环 tick 方式运行的成人动漫图像生成管线：从多个图源（imagefap、rule34、danbooru 等）随机抓取图片，用 OpenAI 兼容端点上的本地视觉 LLM 打 danbooru 风格标签，将标签或自然语言 prompt 送入 ComfyUI 生成新图并保存到 runs.jsonl。提供 pipeline.py 单次运行 CLI 与 app.py Gradio 控制面板两种方式，支持 UNET/checkpoint 两类模型加载、最多 6 个 LORA、可保存的模型与图源预设。仅限个人合法成人用途，面向成年用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 抓取→打标→生成→保存的四步自动循环，可调间隔与启停控制
- 视觉 LLM 经 OpenAI 兼容 /v1/chat/completions 端点提供标签
- 支持 UNET（Anima、Krea2、Flux 等）与内嵌 CLIP/VAE 的 checkpoint 模型
- Gradio 控制面板含模型、采样、打标、图源四个配置页

## 适用场景

- 批量从 booru 图源随机取样并生成同风格变体图
- 用本地视觉 LLM 自动给图片打 danbooru 标签再驱动出图
- 通过 Gradio 面板调参并长时间挂机自动生成

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: An autonomous NSFW anime image pipeline: pull a random adult image → caption it
> L18: 2. **Tag** it with a vision LLM served over an OpenAI-compatible
> L26: - One-shot CLI (`pipeline.py`) and a Gradio control panel (`app.py`).

## 星数曲线

```mermaid
xychart-beta
    title "emersonsorrel/hentai-pipeline 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-07", "2026-12-28", "2027-01-01"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-02 10 → 2027-01-01 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `be13ded564e5` · [字段定义](../../DATASET.md)*
