# promisearchway/sd-webui-forge-portable

⭐ 175 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/promisearchway/sd-webui-forge-portable) · 个人维护 · 中文 README

**Windows 免安装版 SD WebUI Forge 图像生成整合包**

面向 Windows 10/11 x64 的 SD WebUI Forge 预配置独立发行包，内置 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，宣称无需全局 Python 环境或手动编译即可启动。提供浏览器 WebUI 与 OpenAI 兼容 API 端点，将 checkpoints、LoRA 与 workflow JSON 组织在单一便携目录。安装途径为门户页面 setup 命令或下载离线 .zip 解压，最低 4 GB 内存，vcruntime140.dll 随包附带。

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

- 免配置启动 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点
- 内置 CUDA 12.8、Triton、FlashAttention-2 与 SageAttention 内核
- GGUF/FP8 低显存量化，面向 8–24 GB NVIDIA RTX GPU
- 便携式模型与 LoRA 目录管理

## 适用场景

- Windows 上免编译直接运行 SD WebUI Forge 生图
- 低显存 GPU 上以 GGUF/FP8 量化运行模型
- 通过本地 API 端点接入生图服务

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L13: **SD WebUI Forge** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8
> L17: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "promisearchway/sd-webui-forge-portable 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 174 --> 179
    line [178, 175]
```

2026-12-02 178 → 2026-12-03 175（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `98f6876ee1e7` · [字段定义](../../DATASET.md)*
