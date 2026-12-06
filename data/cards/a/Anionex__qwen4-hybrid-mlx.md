# Anionex/qwen4-hybrid-mlx

⭐ 6 · Metal · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/Anionex/qwen4-hybrid-mlx) · 个人维护 · 中文 README

**在 Apple Silicon Mac 上合并并运行 Qwen4-35B-A3B 的推理调优项目**

面向 Apple Silicon Mac 用户提供 Qwen4-35B-A3B 混合精度权重的合并、验证与本地推理流程：从 Hugging Face/ModelScope 下载分片合并为 MLX 权重，用 MLX 脚本验证文本生成，或编译 Splash 引擎启动支持文本和图片输入的本地 API（OpenAI 风格接口）。提供 OpenUncensored 权重副本制作、DFlash2 草稿输入修正、Engram 缓存模式、NVFP4 KV 缓存等配置，并附 M5 Pro 48 GiB 上的吞吐实测数据。需要 macOS 26.4+、Xcode、Metal Toolchain，建议 50 GiB 磁盘空间。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合精度合并脚本：专家 gate/up 4-bit、down 5-bit、注意力 8-bit 量化
- Splash 引擎本地 API 支持文本与图片输入，128K 上下文
- OpenUncensored 编辑副本生成与拒答行为对照测试（50 题）
- NVFP4 KV 缓存与 Engram 全表常驻两种内存优化模式

## 适用场景

- 在 Mac 上本地运行支持图文输入的 Qwen4-35B-A3B 服务
- 复现不同缓存与量化配置下的推理吞吐测试
- 基于 OpenUncensored 编辑方向制作无拒答行为的权重副本

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: 在 Apple 芯片 Mac 上合并 Qwen4-35B-A3B 权重，用 MLX 验证文本输出，或用 Splash 启动支持文本和图片的本地 API。语言模型主体来自 Unsloth，PLE/Engram、视觉编码器和 MTP 头
> L111: ## 启动本地 API


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `2ab06d2dc8b9` · [字段定义](../../DATASET.md)*
