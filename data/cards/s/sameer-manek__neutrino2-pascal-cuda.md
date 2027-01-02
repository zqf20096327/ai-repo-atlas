# sameer-manek/neutrino2-pascal-cuda

⭐ 10 · Cuda · MIT · 推送 2026-12-29 · [GitHub](https://github.com/sameer-manek/neutrino2-pascal-cuda) · 个人维护

**在 Pascal 老卡（GTX 1080 Ti）上用 CUDA 内核运行 Neutrino-2 的本地推理服务**

llama.cpp v1.1.1 加六个补丁与自写 CUDA 内核的组合，在 llama.cpp 官方不支持的 Pascal 架构卡上即时解码 Fermion Neutrino-2 的压缩权重（专家平均 1.34 bit），并提供 OpenAI 兼容 API 的本地服务器。内置投机解码（draft head）、q8_0 KV 缓存与旋转压缩以支持 128k 上下文。仅限 Linux + CUDA 12 + gcc-13 环境，未在其他架构卡上测试，作者声明为实验性质而非生产软件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 GTX 1080 Ti（150W 功耗限制）上生成 46 tok/s，配合投机解码散文约 50、代码 60-70 tok/s
- q8_0 KV 缓存配合旋转让 11GB 显卡承载 128k 上下文（约 9GB 显存占用）
- 提供 OpenAI 兼容 API 服务器，支持工具调用
- 11 组内核均对照 CPU 参考实现编写测试，附带压力与长上下文测试脚本

## 适用场景

- 手头只有 Pascal 架构老卡时在本地运行 Neutrino-2
- 给本机或 SSH 转发后的编程 agent 提供本地 OpenAI 兼容接口
- 长文档读取与检索场景（最高 128k 上下文）

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Runs Neutrino-2, a language model by Fermion Research, on old NVIDIA
> L7: server with an OpenAI-compatible API.
> L40: Any tool that speaks the OpenAI API can use it, coding agents included: tool calls work. The server has no password

## 星数曲线

```mermaid
xychart-beta
    title "sameer-manek/neutrino2-pascal-cuda 星数(近 6 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 11
    line [3, 6, 8, 9, 10, 10]
```

2026-12-26 3 → 2027-01-02 10（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `4604e6843a7e` · [字段定义](../../DATASET.md)*
