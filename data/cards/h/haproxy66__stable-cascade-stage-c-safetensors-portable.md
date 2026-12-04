# haproxy66/stable-cascade-stage-c-safetensors-portable

⭐ 89 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/haproxy66/stable-cascade-stage-c-safetensors-portable) · [官网](https://dleading.com/setup-hub.php?project=stable-cascade-stage-c-safetensors-portable) · 个人维护 · 中文 README

**Windows 一键包：本地运行 Stable Cascade Stage C 图像生成**

面向 Windows 10/11 x64 用户的预配置独立发行包：内置 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，免全局 Python 环境冲突、免手动编译 C++ wheel。提供浏览器 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，checkpoint/LoRA/工作流 JSON 收纳于单一便携目录，针对 8–24GB 显存的 NVIDIA RTX GPU 做显存卸载。安装途径为门户安装命令或离线 zip 解压。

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

- 内置 CUDA 12.8、Triton、FlashAttention-2、SageAttention 运行时
- GGUF/FP8 低显存量化，支持 8/12/16/24GB NVIDIA RTX 显卡
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 便携式模型与 LoRA 目录组织

## 适用场景

- 在 Windows 上免环境配置直接运行 Stable Cascade 生成图像
- 低显存 GPU 上通过 GGUF/FP8 量化生成
- 通过 OpenAI 兼容 API 在本地调用图像生成服务

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L13: **stable cascade stage c.safetensors** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bu
> L20: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "haproxy66/stable-cascade-stage-c-safetensors-portable 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 76 --> 237
    line [224, 219, 89]
```

2026-12-02 224 → 2026-12-04 89（-135）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `2ac4df676b8d` · [字段定义](../../DATASET.md)*
