# vazquez508/comfyui-inpaint-workflow-cuda

⭐ 169 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/vazquez508/comfyui-inpaint-workflow-cuda) · 个人维护

**面向 Windows 用户的预配置 ComfyUI inpaint 便携发行包**

自述为 Windows 10/11 x64 的独立发行版，捆绑 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，免全局 Python 环境冲突与手动编译。启动本地 WebUI（127.0.0.1:7860）及 OpenAI 兼容 API 端点，checkpoint、LoRA 与 workflow JSON 集中在单个便携目录。安装方式为门户页下载安装命令或离线 .zip 解压。针对低显存（8–24GB）NVIDIA RTX GPU 提供量化显存卸载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预捆绑 CUDA 12.8、Triton、FlashAttention-2 运行时
- GGUF/FP8 低显存量化，覆盖 8/12/16/24GB 显存档位
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- checkpoint/LoRA/workflow 统一便携目录管理

## 适用场景

- 在 Windows 机器上免编译运行 ComfyUI inpaint 工作流
- 低显存 NVIDIA RTX GPU 上运行量化模型
- 本地启动兼容 OpenAI API 的图像服务端点

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L13: **ComfyUI inpaint workflow** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with
> L18: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-
> L31: |**Memory**|4 GB RAM minimum (8 GB+ recommended)|

## 星数曲线

```mermaid
xychart-beta
    title "vazquez508/comfyui-inpaint-workflow-cuda 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 168 --> 180
    line [179, 169]
```

2026-12-02 179 → 2026-12-03 169（-10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `164b66c106d4` · [字段定义](../../DATASET.md)*
