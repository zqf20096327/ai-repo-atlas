# ricecake000/ComfyUI-Krea2-Anime-Capgen

⭐ 5 · Python · MIT · 推送 2026-11-17 · [GitHub](https://github.com/ricecake000/ComfyUI-Krea2-Anime-Capgen) · 个人维护

**为 ComfyUI 用户将 Danbooru 标签转成 Krea 2 Anime 风格训练式 caption**

一个 ComfyUI 自定义节点，将少量 Danbooru 标签组装为 Krea 2 Anime 微调模型训练 caption 风格的提示文本。不使用 LLM，每条 caption 由从真实训练 caption 中抽取的完整短语组拼装而成，同标签同 seed 输出确定；CPU 上单条生成耗时不到 1 秒。首次运行从 Hugging Face 下载约 450 MB 数据并校验 sha256，支持离线手动安装与环境变量配置。附标签自动补全、3 个示例文生图工作流与单元测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无 LLM、纯短语组拼装生成 caption，同输入同 seed 输出确定
- 节点内 Danbooru 标签自动补全，显示训练图数与 post 数
- 支持排除标签、overlay/scene 文本开关与外观来源混合控制
- 首次下载按固定 revision 与 sha256 校验，支持离线/手动安装

## 适用场景

- 为 Krea 2 Anime 微调模型快速编写匹配其训练风格的提示词
- 批量为图像打训练风格 caption
- 在 ComfyUI 中直接排队的读取 caption 再接渲染流程

## 场景标签

`提示工程` `微调` · 领域:Agent 开发

## 证据(README 行号)

> L3: A ComfyUI node that turns a few Danbooru tags into a caption in the style of the training captions of
> L7: It uses no LLM. Each caption is assembled from whole phrase groups copied out of real training captions,

## 星数曲线

```mermaid
xychart-beta
    title "ricecake000/ComfyUI-Krea2-Anime-Capgen 星数(近 4 点)"
    x-axis ["2026-12-06", "2026-12-18", "2026-12-21", "2026-12-23"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-06 3 → 2026-12-23 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `52757cb2c1e7` · [字段定义](../../DATASET.md)*
