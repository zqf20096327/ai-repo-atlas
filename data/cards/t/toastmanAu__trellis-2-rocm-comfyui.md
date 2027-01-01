# toastmanAu/trellis-2-rocm-comfyui

⭐ 13 · MIT · 推送 2026-12-14 · [GitHub](https://github.com/toastmanAu/trellis-2-rocm-comfyui) · 个人维护

**AMD ROCm 上在 ComfyUI 运行 TRELLIS 2 图生 3D 的安装指南与补丁集**

面向 AMD GPU 用户的端到端安装教程与补丁合集：在 ROCm 环境的 ComfyUI 内部署 TRELLIS 2（4B 参数图像转 3D 模型），提供 6 个针对上游安装脚本的补丁（gfx 架构改写、路径重定向、pip 用户安装等）与 2 个节点包修复（BF16 文件名、网格后处理崩溃），并说明 custom_rasterizer 的 HIP 构建与启动参数。在 7900 XTX（gfx1100）上完整测试，RDNA4 由贡献者确认可用。以补丁文件与 shell 脚本形式分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 个机器生成的安装脚本补丁，针对固定上游 commit 验证可应用
- 支持 GGUF Q4（约 2.5 GB）与 BF16（约 8 GB）两种权重格式
- 6 个原生 HIP 扩展（cumesh、flex_gemm、nvdiffrast 等）从源码构建
- 提供 8 GB VRAM 最低配置与低显存选项

## 适用场景

- 在 AMD RDNA3/RDNA4 显卡上搭建图像转 3D 生成流水线
- 在 ComfyUI 中加载 TRELLIS 2 节点并生成 .glb 网格文件
- 排查上游 ROCm 安装脚本在本机环境失败的问题

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L1: # TRELLIS 2 + ComfyUI on AMD ROCm — End-to-End Install Guide
> L3: A working install of microsoft/TRELLIS.2 (image-to-3D, 4B parameter model) inside ComfyUI on AMD GPUs via ROCm. Test
> L20: |**GPU**|AMD Radeon RX 7900 XTX (gfx1100)|Should also work on 7900 XT, 7800 XT, 7700 XT (same Navi 31/32 ISA). 7600

## 星数曲线

```mermaid
xychart-beta
    title "toastmanAu/trellis-2-rocm-comfyui 星数(近 5 点)"
    x-axis ["2026-12-13", "2026-12-16", "2026-12-18", "2026-12-27", "2027-01-01"]
    y-axis "stars" 9 --> 14
    line [10, 11, 12, 13, 13]
```

2026-12-13 10 → 2027-01-01 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `a8e068978de4` · [字段定义](../../DATASET.md)*
