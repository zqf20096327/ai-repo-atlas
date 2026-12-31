# lonecatone23/comfyUI-BlackwellAttentionFix

⭐ 10 · Python · MIT · 推送 2026-07-26 · [GitHub](https://github.com/lonecatone23/comfyUI-BlackwellAttentionFix) · 个人维护 · 中文 README

**为 RTX 50 系用户修复 ComfyUI xformers 崩溃的自定义节点**

一个运行时 ComfyUI 自定义节点，用于阻止 NVIDIA Blackwell GPU（RTX 5090/5080/5070）上运行 Krea2 Identity Edit 时出现的 xformers NotImplementedError。机制是将 ComfyUI 的注意力入口点重定向到内置 attention_pytorch（SDPA）实现。提供 bypass（默认空操作）与 pytorch（检测到 Blackwell 时强制原生注意力）两种模式，通过复制文件到 custom_nodes 目录并重启 ComfyUI 安装，仅依赖 ComfyUI 与 PyTorch，仅需 RTX 50 系用户使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将注意力入口重定向到兼容 compute capability 12.0 的 PyTorch SDPA 实现
- 提供 bypass/pytorch 两种模式，bypass 为空操作可安全共享工作流
- 不卸载或不破坏 xformers，无需 --disable-xformers 启动参数
- 兼容 Krea2、Flux、SDXL、SD1.5、Wan、LTX 等走标准注意力路径的模型

## 适用场景

- RTX 50 系显卡上运行 Krea2 Identity Edit 遇到 no operator found 报错时修复
- 在共享工作流中保留修复节点而不影响他人配置

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L6: Runtime ComfyUI node that prevents the common xformers crash on NVIDIA Blackwell GPUs (RTX 5090 / 5080 / 5070):
> L13: It works by redirecting ComfyUI’s attention entry points to the built-in `attention_pytorch` (SDPA) implementation,
> L58: # 🚫 This node is purely for the **RTX 50xx** users. All other users can delete it

## 星数曲线

```mermaid
xychart-beta
    title "lonecatone23/comfyUI-BlackwellAttentionFix 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-31"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-26 10 → 2026-12-31 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `0462693033df` · [字段定义](../../DATASET.md)*
