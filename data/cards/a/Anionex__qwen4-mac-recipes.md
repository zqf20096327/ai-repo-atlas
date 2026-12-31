# Anionex/qwen4-mac-recipes

⭐ 55 · Metal · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/Anionex/qwen4-mac-recipes) · 个人维护 · 中文 README

**在 Apple Silicon Mac 上运行与调优 Qwen4-35B-A3B 的推理配方**

面向 Apple Silicon Mac 用户的本地推理配方仓库：提供 Hybrid MLX 合并权重与 DFlash2 草稿的下载脚本、Splash 推理引擎构建脚本、本地 OpenAI 风格 API 启动脚本，并附大量在不同量化精度、KV 格式、Engram 缓存模式下的 decode/prefill 实测数据。另提供从原版权重生成 OpenUncensored 副本的编辑脚本，支持 MLX 与 GGUF 两种格式，权重可从 ModelScope/Hugging Face 获取。运行需 macOS 26.4+、Apple C++ 工具链与 Metal Toolchain，实测环境为 48 GiB 统一内存 M5 Pro。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 Hybrid MLX 权重下载、校验与本地合并脚本（merge.py/generate.py）
- Splash 引擎构建与本地 API 服务脚本，支持文本与图片输入
- OpenUncensored 副本编辑脚本，覆盖 MLX 与 GGUF（llama.cpp 工具链）格式
- 多组版本/草稿/缓存模式下的 decode 与 prefill 实测数据表

## 适用场景

- 在 Apple Silicon Mac 上本地部署 Qwen4-35B-A3B 的 OpenAI 风格 API
- 对比不同 KV 格式与缓存配置下的推理速度
- 生成去除拒答行为的模型副本并做拒答率对照测试

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: 在 Apple 芯片 Mac 上运行 Qwen4-35B-A3B，支持文本和图片。正式发布的混合精度权重可从 ModelScope 或 Hugging Face 下载，配套草稿使用 IncoAI DFlash2。下载与安装
> L113: 完成后继续构建 Splash 引擎和启动本地 API。
> L195: 需要 macOS 26.4 或更高版本、Apple C++ 工具链和 Metal Toolchain。`build_splash.py` 获取上游 1.8.2 标签并校验提交 `dc47951c3e2b778f3acae00df

## 星数曲线

```mermaid
xychart-beta
    title "Anionex/qwen4-mac-recipes 星数(近 10 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 16 --> 58
    line [19, 40, 46, 48, 49, 51, 52, 53, 54, 55]
```

2026-12-07 19 → 2026-12-31 55（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `6bbffb0912bd` · [字段定义](../../DATASET.md)*
