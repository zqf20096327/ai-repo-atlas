# alexfrih/qwen4-cpu

⭐ 6 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/alexfrih/qwen4-cpu) · 个人维护

**在纯 CPU 上以 13-85 tok/s 运行 Qwen4-35B-A3B 的本地推理方案**

基于对 ik_llama.cpp 的 9 个 C++/SIMD 补丁与 GSQ3-HCQ5-F32R 量化，在无 GPU 的 PC、Mac 或低价 VPS 上运行 Qwen4-35B-A3B（56.4B MoE），内存占用 7.6-14 GiB（n-gram 稀疏表从 NVMe 流式读取）。提供 Linux/Windows 预编译二进制、macOS Apple Silicon 自动编译、Docker 镜像与 VPS 一键脚本，内置 Web Chat、零密钥本地搜索与 OpenAI /v1 API。面向希望在 CPU 环境本地部署该模型的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预编译 AVX2/AVX2+VNNI/AVX-512 二进制，Linux/Windows 零编译安装
- --low-ram 模式下 7.6 GiB 运行，n-gram 表从 NVMe 流式加载
- 内置 Web Chat 与零密钥本地网页搜索（Wikipedia/GitHub/arXiv 等）
- 提供 OpenAI /v1 兼容 API 与 OpenCode 配置示例

## 适用场景

- 在没有 GPU 的 VPS 上自建本地大模型聊天与 API 服务
- 在 8-16 GB 内存的笔记本或台式机上运行 Qwen4
- 给 OpenCode 等编码工具接一个纯 CPU 的本地模型后端

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L1: qwen4-cpu: Run Alibaba Qwen4-35B-A3B (56.4B MoE) at 13 to 85 tok/s on pure CPU (PC, Mac, or €8.49 to €110/mo VPS, ze
> L20: Run Alibaba's 56.4B-parameter `Qwen4-35B-A3B` at **13 to 85 tok/s** on ordinary CPUs with **zero GPU**, on a deskto
> L24: - **Zero-friction setup:** Prebuilt `AVX2`/`AVX2+VNNI`/`AVX-512` binaries (`v1.2.0`) for Linux `x86_64` and standal

## 星数曲线

```mermaid
xychart-beta
    title "alexfrih/qwen4-cpu 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-21 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f2b7dbbcda07` · [字段定义](../../DATASET.md)*
