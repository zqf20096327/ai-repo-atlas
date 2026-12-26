# wkentaro/osam

⭐ 135 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/wkentaro/osam) · 个人维护

**本地运行 SAM/YOLO-World 等可提示视觉模型的 Python 库与 CLI**

Osam 是一个 Python 库与 CLI，在本地运行 SAM、SAM2、SAM3、EfficientSAM、YOLO-World 等开源可提示视觉模型，提供 CLI、Python 与 HTTP 三种接口。模型经 onnxruntime 在 CPU、CUDA、WebGPU 或 CoreML 上推理，支持点、框、文本提示及视频跟踪；`osam serve` 提供共享服务，其命令与 HTTP API 仿照 Ollama，模型可从镜像端点按 SHA-256 校验下载。labelme 等应用嵌入它使用；SAM3 在 CUDA 上需 Python 3.11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 SAM/SAM2/SAM3/EfficientSAM/YOLO-World 共 11 个规格的模型下载与运行
- 提供 CLI、Python（osam.Client）与 HTTP API 三种调用方式
- 可在 CPU、CUDA、WebGPU、CoreML 上推理，支持 --device/OSAM_ONNX_PROVIDERS 选择执行后端
- 支持点、框、负框、文本提示及视频目标跟踪，附带基准测试脚本

## 适用场景

- 在本地给图像生成分割掩码或按文本检测目标
- 为标注工具（如 labelme）提供模型推理后端
- 对视频帧序列做目标跟踪
- 在离线/受限网络环境通过镜像端点下载模型权重

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L5: *Osam* (/oʊˈsɑm/) is a Python library and CLI that runs open-source promptable
> L14: - **Promptable Vision Models** - Segment Anything Model (SAM), SAM2, SAM3, EfficientSAM, YOLO-World;
> L171: `cpu`, `cuda`, `coreml` and `webgpu` are supported. An unavailable device raises an

## 星数曲线

```mermaid
xychart-beta
    title "wkentaro/osam 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-09", "2026-12-25", "2026-12-26"]
    y-axis "stars" 132 --> 136
    line [133, 134, 135, 135]
```

2026-11-27 133 → 2026-12-26 135（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `2993faa0d3cf` · [字段定义](../../DATASET.md)*
