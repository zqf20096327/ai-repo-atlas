# 3dkomao-spec/ComfyUI-Z-L3

⭐ 7 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/3dkomao-spec/ComfyUI-Z-L3) · 个人维护 · 中文 README

**为 ComfyUI 提供三级显存/内存/磁盘模型权重卸载节点**

面向 ComfyUI 的模型权重卸载插件，提供 Z-L3-Offload 与 Z-L3-Cleanup 两个节点。前者将模型权重按安全预算分三层管理：显存常驻、锁页系统内存缓存、磁盘 .bin 缓存（写一次、之后复用）；LoRA 以运行时 GPU 侧分层补丁应用，一份基础模型缓存可搭配任意 LoRA 组合。节点自动实测显存/内存并统一规划三层，内置低显存注意力与分块前馈，输出与原始推理逐位一致。为 MiniMax H3 BF16 设计，测试环境为 16/32 GiB 显存、64 GiB 系统内存运行 40 GB BF16 剪枝版模型。安装方式为复制文件夹到 custom_nodes 并重启 ComfyUI，要求 ComfyUI v0.48.1+ 与 CUDA GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三级（显存+锁页内存+磁盘）权重卸载，磁盘缓存写一次后永久复用
- 动态分档：每次生成实测空闲显存/内存统一规划三层
- 一份基础模型缓存可搭配任意 LoRA 组合，切换 LoRA 无需重建缓存
- 采样统计与内存诊断日志输出

## 适用场景

- 在 16 GB 显存级显卡上运行超出显存容量的 40 GB BF16 视频生成模型
- 频繁切换 LoRA 组合而不想重复构建模型缓存
- 采样后自动释放显存/内存供 VAE 解码与后续任务使用

## 场景标签

`视频生成` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L9: 面向 ComfyUI 的三级（显存 + 锁页内存 + 磁盘）模型权重卸载插件，使用**以基础模型命名的可复用磁盘缓存**。
> L23: **中文** — 模型权重在安全预算内尽可能贴近 GPU。磁盘缓存**只写入一次**，之后每次运行都复用。LoRA 补丁在运行时作为 GPU 侧的分层补丁应用，因此**一份缓存的基础模型可搭配任意 LoRA 组合**，切换 LoR
> L178: - ComfyUI with `comfy.patcher_extension.CallbacksMP` (v0.48.1+).

## 星数曲线

```mermaid
xychart-beta
    title "3dkomao-spec/ComfyUI-Z-L3 星数(近 4 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28"]
    y-axis "stars" 3 --> 8
    line [4, 6, 7, 7]
```

2026-12-24 4 → 2026-12-28 7（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `7b5e3f0408bb` · [字段定义](../../DATASET.md)*
