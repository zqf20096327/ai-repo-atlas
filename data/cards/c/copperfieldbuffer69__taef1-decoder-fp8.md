# copperfieldbuffer69/taef1-decoder-fp8

⭐ 193 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/copperfieldbuffer69/taef1-decoder-fp8) · 个人维护 · 中文 README

**TAEF1 Decoder 的 Windows 便携整合包：解压即运行的本地生成工作室**

预配置的 Windows 10/11 x64 独立发行版，捆绑 CUDA 12.8、Triton、FlashAttention-2/SageAttention 及 GGUF/FP8 量化运行时，宣称免去全局 Python 环境冲突与手动编译 C++ wheel。提供一键启动的浏览器 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，模型检查点、LoRA 与工作流 JSON 存放于单一便携目录。支持 8/12/16/24GB 显存的低显存量化卸载。安装方式为门户页面给出的安装命令或下载离线 zip 解压。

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

- 捆绑 CUDA 12.8、Triton、FlashAttention-2/SageAttention 运行时，解压即启动
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- GGUF/FP8 低显存量化，面向 8–24GB NVIDIA RTX 显卡
- 便携式模型/LoRA/工作流目录组织

## 适用场景

- 在 Windows 上免配置环境直接运行 TAEF1 Decoder 生成
- 低显存显卡上通过 FP8/GGUF 量化运行生成任务
- 通过 OpenAI 兼容 API 在本地程序中调用生成功能

## 场景标签

`图像生成` `推理引擎` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L13: **TAEF1 Decoder** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8,
> L19: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-
> L63: `taef1` · `taef1 decoder pro` · `taef1 decoder x64` · `taef1 decoder windows 11` · `taef1 decoder portable` · `olla

## 星数曲线

```mermaid
xychart-beta
    title "copperfieldbuffer69/taef1-decoder-fp8 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 192 --> 204
    line [203, 193]
```

2026-12-02 203 → 2026-12-03 193（-10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 low · 依据 README sha `8af0ae9ef104` · [字段定义](../../DATASET.md)*
