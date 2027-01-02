# kleinicke/fastforks

⭐ 97 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/kleinicke/fastforks) · [官网](https://fastforks.dev) · 个人维护

**统一 API 的加速视觉模型库：按 id 加载即得原网络输出**

为已发布的视觉模型（立体匹配、深度估计、SAM 分割、目标检测、OCR、位姿、插值等 20 余类任务）提供统一加载接口，加载后输出与原网络一致。每个模型有两个后端：portable 为原网络 PyTorch 实现（CPU/NVIDIA CUDA/Apple MPS 验证），kernels 为自研 CUDA/Metal 内核（RTX 20 系及以上、Apple silicon），auto 模式在可用处自动选 kernels。权重首次使用时下载并做 SHA-256 校验，非商业许可权重默认不下载。提供 pip 包与 ComfyUI 节点包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 20+ 视觉任务统一 API，按模型 id 加载即调用
- portable/kernels 双后端，auto 模式自动选择
- 权重 SHA-256 校验、非商业权重默认隔离（FASTFORKS_NONCOMMERCIAL=1）
- 提供 fastforks bench/doctor/download CLI 与 ComfyUI 节点包

## 适用场景

- 在应用中以统一接口调用多类视觉模型（深度/分割/检测/OCR）
- 在支持的 NVIDIA/Apple GPU 上用内核加速推理
- 在 ComfyUI 工作流中按任务节点使用这些模型
- 按模型页的商业许可标志筛选可商用模型

## 场景标签

`图像视频处理` `目标检测` `OCR` `推理引擎` · 领域:感知与多模态

## 证据(README 行号)

> L3: Faster versions of published vision models behind one API: stereo matching, monocular and multi-view depth, image
> L5: You load a model by its id and get the original network's output, faster.
> L10: Every model has two backends; kernels run only where the GPU and driver fit (otherwise `auto` uses portable):

## 星数曲线

```mermaid
xychart-beta
    title "kleinicke/fastforks 星数(近 14 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 63 --> 100
    line [66, 67, 68, 69, 70, 80, 83, 85, 88, 91, 93, 96, 97, 97]
```

2026-12-16 66 → 2027-01-02 97（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `2b6455fe2caf` · [字段定义](../../DATASET.md)*
