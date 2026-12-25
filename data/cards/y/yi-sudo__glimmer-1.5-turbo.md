# yi-sudo/glimmer-1.5-turbo

⭐ 3 · C++ · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/yi-sudo/glimmer-1.5-turbo) · 个人维护

**单 GPU 运行 Meta 30B 模型的 C++/CUDA 推理引擎**

基于 NInfer 引擎（Apache-2.0） fork 的推理服务仓库，针对 Meta 发布的 Muse Glimmer 1.5 30B NVFP4 权重做调优与测试：实现 DFlash-2 投机解码、多请求批处理、前缀缓存，提供 OpenAI 与 Anthropic 兼容的 HTTP API。需自行编译（CMake/CUDA 13），先转换权重再启动服务；仅在 RTX 5090 与 RTX PRO 6000 Blackwell 两款 GPU 上测试过，权重转换后约 20 GiB，运行占约 35 GB 显存。附带基准脚本与 91 个测试文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- DFlash-2 投机解码与多请求并发批处理
- OpenAI/Anthropic 兼容 HTTP API，客户端可直接接入
- 前缀缓存支持多轮 agent 会话复用系统提示词
- 提供吞吐基准脚本 tools/bench/glimmer_throughput.py 可复现测量

## 适用场景

- 在单张 RTX Blackwell GPU 上以 HTTP API 服务 Muse Glimmer 1.5 30B 模型
- 为多个并发 coding agent 提供共享前缀缓存的推理后端
- 复现 README 中的吞吐与质量对比测量

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Meta's 30B dense model on a native C++/CUDA engine: DFlash-2 speculative decoding, multi-request
> L109: 4. Run `build/rtx5090-release/apps/ninfer-serve --config glimmer.toml` and point any OpenAI or Anthropic client at
> L142: - Engine: NInfer by Neroued (Apache-2.0). This repository

## 星数曲线

```mermaid
xychart-beta
    title "yi-sudo/glimmer-1.5-turbo 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `05b9d875af74` · [字段定义](../../DATASET.md)*
