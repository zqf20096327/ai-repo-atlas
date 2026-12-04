# Haidra-Org/hordelib

⭐ 74 · Python · AGPL-3.0 · 推送 2026-11-23 · [GitHub](https://github.com/Haidra-Org/hordelib) · [官网](https://hordelib.org) · 组织维护

**供 AI Horde 以编程方式运行 ComfyUI 推理管线的封装库**

horde-engine 将固定 commit 的 ComfyUI 封装为 Python 库（PyPI 包 horde-engine，模块 hordelib），使 AI Horde 能以编程方式运行 ComfyUI 设计的推理管线，自 v1.0.0 起是 AI Horde 的默认推理后端。机制：initialise() 完成引导与 ComfyUI 导入，公共 API 位于 hordelib.api，管线经注册表按 tier 选择后由进程内 ComfyUI 后端执行；manifest.json 固定 ComfyUI commit 与外部自定义节点。限制：需要 NVIDIA GPU 与 CUDA，initialise() 会清空 sys.argv 且禁止含空格的开发路径，音频生成不受支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 封装固定 commit 的 ComfyUI，提供公共 API 编程调用
- 注册表驱动的管线选择与类型化 payload 校验
- manifest 固定 ComfyUI commit 与外部自定义节点
- 支持按 CUDA/ROCm/CPU 构建选择 PyTorch wheel

## 适用场景

- 作为 AI Horde worker 的推理后端生成图像
- 以编程方式批量运行 ComfyUI 设计的管线
- 为 AI Horde 开发与添加新图像生成管线

## 场景标签

`图像生成` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L13: `horde-engine` wraps a pinned commit of ComfyUI so the AI Horde can run ComfyUI-designed inference pipelines progra
> L116: |**Public API**|`hordelib/api.py`|Declared consumer surface. Workers import from here only.|
> L46: Requires an NVIDIA GPU with CUDA. On Linux, install the NVIDIA CUDA Toolkit first. Systems with 16 GB RAM or less n

## 星数曲线

```mermaid
xychart-beta
    title "Haidra-Org/hordelib 星数(近 5 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-19", "2026-11-28", "2026-12-04"]
    y-axis "stars" 71 --> 75
    line [73, 72, 73, 74, 74]
```

2026-11-01 73 → 2026-12-04 74（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `c4cdfe87f65c` · [字段定义](../../DATASET.md)*
