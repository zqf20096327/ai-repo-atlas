# Deen-Media/dgx-monarch

⭐ 75 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Deen-Media/dgx-monarch) · 组织维护

**在两台 NVIDIA DGX Spark 上跨机分布式生成图像与视频的 ComfyUI 扩展**

以 ComfyUI custom_nodes 形式安装的分布式渲染扩展：提供模型加载器、采样器与内存控制节点，将受支持的图像/视频任务在一对 DGX Spark 间做 Ulysses/序列切分、Fleet 双提示并行或 FSDP 权重分片，附带 77 个示例工作流、`dgxm top` 终端监控与可选的浏览器 Studio 工作台。依赖既有 ComfyUI 安装与匹配的双机环境，README 声明仅记录 DGX Spark 上的运行结果，单 GPU 与短渲染场景收益有限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨两台 DGX Spark 分布式渲染图像与视频（Ulysses/cfg2 切分、Fleet 并行、FSDP 分片）
- 提供 77 个示例工作流与模板入口，覆盖 Krea2、MiniMax H3、Ideogram4、Qwen Image 等模型家族
- `dgxm top` 与 ComfyUI 侧边栏显示内存、渲染进度与连接状态
- 支持通过编码代理按 SKILL.md 完成安装与恢复流程

## 适用场景

- 在两台 DGX Spark 上缩短大尺寸图像或长视频的渲染等待
- 用 Fleet 在两块 GPU 上同时跑不同提示词
- 用 FSDP 分片加载超出单机显存的模型权重
- 让编码代理按文档指引自动完成集群安装与验证

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: # Use both Sparks in ComfyUI
> L9: Generate images and video across two DGX Sparks from one ComfyUI window. Split a render between the GPUs, run separa
> L156: You need an existing ComfyUI installation. For the tested two-Spark setup, both hosts need matching software and m

## 星数曲线

```mermaid
xychart-beta
    title "Deen-Media/dgx-monarch 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-14", "2026-12-16", "2026-12-19", "2026-12-24", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 61 --> 76
    line [62, 63, 64, 65, 66, 67, 75, 75]
```

2026-12-03 62 → 2027-01-02 75（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `ed208cab4139` · [字段定义](../../DATASET.md)*
