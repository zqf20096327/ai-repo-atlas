# eduardoabreu81/sd-civitai-browser-neo

⭐ 25 · Python · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/eduardoabreu81/sd-civitai-browser-neo) · 个人维护

**Forge Neo/reForge 的 CivitAI 模型浏览下载管理扩展**

面向 Stable Diffusion WebUI Forge Neo 与 reForge 的扩展，在 WebUI 内直接浏览、下载和管理 CivitAI 模型库。机制上支持多来源适配器（CivitAI/CivArchive/ModelScope/Arc en Ciel）、本地模型标签页的改名/更新/删除、基于 CivitAI 标签自动建议的 LoRA 分类（存到 .json sidecar）、按基础模型自动归档子文件夹、磁盘用量仪表盘，以及 Aria2 多连接下载与队列恢复。限制：仅运行在 Forge Neo（Gradio 4.40）或 reForge（Gradio 6），Forge Classic/A1111 需改用另一项目 sd-civitai-browser-ex；Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 WebUI 内直接浏览 CivitAI，支持 CivitAI/CivArchive/ModelScope 等多来源
- LoRA 分类自动建议，归档到 Lora/<base>/<category>/ 子文件夹
- Aria2 多连接高速下载，队列可跨会话恢复，含哈希校验
- 磁盘用量仪表盘与孤儿文件检测，可导出 CSV/JSON

## 适用场景

- 在 Forge Neo 里不下网页直接搜索并下载 CivitAI 模型
- 批量整理本地 LoRA 分类与按基础模型自动归档
- 追踪已装模型的过期版本并批量更新
- 统计模型库磁盘占用并清理最大文件

## 场景标签

 · 领域:图像生成/模型管理工具

## 证据(README 行号)

> L12: > **Extension for Stable Diffusion WebUI Forge - Neo and reForge** · **📖 Full documentation on the Wiki**
> L14: Browse, download, and manage your model library directly inside Forge Neo — multi-source discovery, a self-containe
> L17: > This extension runs on **Forge Neo** (Gradio 4) and **reForge** (Gradio 6). For Forge Classic or Automatic1111, u

## 星数曲线

```mermaid
xychart-beta
    title "eduardoabreu81/sd-civitai-browser-neo 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-10", "2026-12-25"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-11-26 24 → 2026-12-25 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `b5f810b541b7` · [字段定义](../../DATASET.md)*
