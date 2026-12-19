# eduardoabreu81/sd-civitai-browser-neo

⭐ 25 · Python · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/eduardoabreu81/sd-civitai-browser-neo) · 个人维护

**Forge Neo/reForge 的 WebUI 扩展：浏览下载管理 CivitAI 模型库**

面向 Forge Neo 与 reForge 的 Stable Diffusion WebUI 扩展，在 WebUI 内直接浏览、下载并管理模型库。支持多来源适配器（CivitAI、CivArchive、ModelScope、Arc en Ciel）、按 URL 直搜、LoRA 分类与 LoraDex、按基础模型自动归档子文件夹、磁盘用量仪表盘、本地模型更新与元数据维护。下载可选用 Aria2 多连接并做哈希校验；依赖宿主 WebUI（Gradio 4.40+/6）与 Python 3.10+。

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

- 多来源浏览：CivitAI、CivArchive、ModelScope、Arc en Ciel 适配器
- 下载队列断线可恢复，Aria2 多连接下载与哈希完整性校验
- 按基础模型/LoRA 分类自动归档子文件夹，支持回滚（保留 5 份备份）
- 本地模型面板支持批量更新、重命名、删除与元数据修复

## 适用场景

- 在 WebUI 内一站式浏览下载 CivitAI 模型与 LoRA
- 整理本地模型库：自动按基础模型分文件夹并清理孤立文件
- 找回已从 CivitAI 下架模型的元数据

## 场景标签

 · 领域:AI 绘图工具/模型管理

## 证据(README 行号)

> L12: > **Extension for Stable Diffusion WebUI Forge - Neo and reForge** · **📖 Full documentation on the Wiki**
> L17: > This extension runs on **Forge Neo** (Gradio 4) and **reForge** (Gradio 6). For Forge Classic or Automatic1111, u

## 星数曲线

```mermaid
xychart-beta
    title "eduardoabreu81/sd-civitai-browser-neo 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-12-10", "2026-12-19"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-11-20 24 → 2026-12-19 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1da7b2b43454` · [字段定义](../../DATASET.md)*
