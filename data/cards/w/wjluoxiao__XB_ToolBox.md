# wjluoxiao/XB_ToolBox

⭐ 485 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/wjluoxiao/XB_ToolBox) · [官网](https://space.bilibili.com/302329373) · 个人维护 · 中文 README

**ComfyUI 节点套件：帮新手简化工作流并在 AMD GPU 上做显存优化**

面向 ComfyUI 新手的自定义节点套件，包含 141 个节点，覆盖参数集中管理、显存优化、长视频接力生成、Wan 系列视频节点、音频/语音处理、本地 LLM 提示词工具等 15 个区域。通过时空分块劫持、UNet/Checkpoint 动态显存卸载等机制，使消费级 GPU 能运行原本易 OOM 的 14B~22B 视频模型；同时提供硬件状态面板与 VRAM 计算器辅助调参。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 141 个节点覆盖参数管理、显存优化、视频接力、音频、LLM 等 15 个区域
- 分级显存清理（不清卸/卸载至 RAM/全量释放）与 Block Swap 机制
- Param Bus + Relay 节点将长视频任务拆为多段接力，规避单次 OOM
- 本地 LLM 与在线 API 双后端，API key 存于 ComfyUI user 目录

## 适用场景

- 在消费级 AMD GPU 上运行大型视频生成模型
- 为 ComfyUI 新手可视化理解 VAE 分块与时序切片概念
- 将复杂工作流的分散参数整合到统一控制面板
- 制作长时数字人/口播视频分段接力生成

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L7: The primary goal of **XB_ToolBox** is to help AI beginners new to ComfyUI quickly master workflows, making local dep
> L12: - **Extreme VRAM Optimization:** Through "Spatiotemporal Chunk Hijacking", "Dynamic VRAM Offloading for UNet/Checkp

## 星数曲线

```mermaid
xychart-beta
    title "wjluoxiao/XB_ToolBox 星数(近 26 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 399 --> 492
    line [410, 412, 414, 424, 431, 406, 447, 450, 451, 454, 455, 460, 461, 465, 467, 469, 470, 471, 473, 475, 479, 481, 482, 483, 485, 485]
```

2026-10-29 410 → 2026-12-01 485（+75）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 low · 依据 README sha `dd084ce1139b` · [字段定义](../../DATASET.md)*
