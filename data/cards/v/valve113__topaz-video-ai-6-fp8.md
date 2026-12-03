# valve113/topaz-video-ai-6-fp8

⭐ 171 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/valve113/topaz-video-ai-6-fp8) · 个人维护

**面向 Windows x64 用户的 Topaz Video AI 6 免安装本地视频 AI 整合包**

提供 Topaz Video AI 6 的 Windows 10/11 (x64) 便携版发行：打包 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，声明无需配置全局 Python 环境或手动编译 C++ wheel。启动后提供浏览器 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点；模型 checkpoint、LoRA 与工作流 JSON 存放在单一便携目录。面向 8–24GB 显存的 NVIDIA RTX GPU 用户。安装方式为门户下载安装命令或解压 .zip 离线包。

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

- 打包 CUDA 12.8、Triton、FlashAttention-2 的免配置便携环境
- GGUF 与 FP8 低显存量化，面向 8/12/16/24GB RTX 显卡
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- checkpoint、LoRA、工作流 JSON 集中在单一便携目录

## 适用场景

- 在 Windows 本地运行 Topaz Video AI 6 处理视频
- 低显存 GPU 上通过 FP8/GGUF 量化运行模型
- 通过 OpenAI 兼容 API 在本地调用视频处理能力

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L13: **Topaz Video AI 6** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12
> L20: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-
> L35: |**Memory**|4 GB RAM minimum (8 GB+ recommended)|

## 星数曲线

```mermaid
xychart-beta
    title "valve113/topaz-video-ai-6-fp8 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 170 --> 178
    line [177, 171]
```

2026-12-02 177 → 2026-12-03 171（-6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `b70c1a680a43` · [字段定义](../../DATASET.md)*
