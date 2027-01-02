# hiruhiru2005/sync-strata

⭐ 171 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/hiruhiru2005/sync-strata) · 个人维护

**家庭单卡电脑本地运行大模型的一键式 Windows/Linux 应用**

Sync-Strata 是 Strata 引擎的 fork，以 FITQ v2.0.0 量化格式在单台家用 PC 上运行 Balt v2、Sync v2、Melc v2 三族共 12 个模型。安装器探测 GPU 后下载匹配后端（CUDA 13/AMD HIP/Vulkan），首次启动按内存与显存推荐模型；附带 dsh 聊天应用，支持桌面、手机扫码、命令行与 OpenAI 兼容 API 访问。仅支持 AVX2 CPU 与列出的 GPU，Mac 不支持；旧版模型包与上游 Strata/llama.cpp 不兼容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 3 族 × 4 档共 12 个模型，按 RAM/VRAM/iGPU 自动推荐并显示适配徽章
- 支持 NVIDIA CUDA 13、AMD HIP（含 Strix Halo UMA）与 Vulkan 三种后端
- 附带 dsh 聊天应用，提供桌面、手机二维码、CLI 与 OpenAI/Anthropic 兼容 API
- 支持版本回滚、模型 KV 缓存、联网搜索（经 RustXNG）等运行期机制

## 适用场景

- 在一块消费级 GPU 或 iGPU 的家用电脑上本地运行大模型聊天
- 通过 OpenAI 兼容 API 让本机程序调用本地模型
- 根据内存和显存配置挑选合适大小的模型档位

## 场景标签

`推理引擎` `模型量化` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L8: The engine is a fork of Strata. In v0.3.0, the quantization format and engine have been upgraded to **FITQ v2.0.0**,
> L9: A chat app (dsh) comes with the engine, and you can use it from the desktop app, your phone, the command line, or an
> L72: - **API**: `http://127.0.0.1:8080/v1` (OpenAI-compatible `/v1/chat/completions`, `/v1/responses`, `/v1/models`; Ant

## 星数曲线

```mermaid
xychart-beta
    title "hiruhiru2005/sync-strata 星数(近 21 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 134 --> 174
    line [137, 139, 142, 143, 144, 145, 147, 148, 152, 158, 160, 161, 162, 163, 165, 166, 167, 168, 169, 171, 171]
```

2026-12-04 137 → 2027-01-02 171（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `5b52a0d57dd0` · [字段定义](../../DATASET.md)*
