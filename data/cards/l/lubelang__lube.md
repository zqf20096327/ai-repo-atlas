# lubelang/lube

⭐ 5 · C · MIT · 推送 2026-12-30 · [GitHub](https://github.com/lubelang/lube) · 个人维护

**纯 C99 实现的通用系统编程语言，带 llm/nn 等插件**

Lube 是从零用纯 C99 编写的通用与系统编程语言：无 GC、无借用检查器、无 null，采用单所有者值语义（copy-on-write、短字符串优化）实现确定性内存释放。支持脚本解释与 `--build --native` 原生编译生成独立二进制，提供显式 `unsafe` 块、C FFI（dlopen/dlsym）、线程隔离与通道并发。内置 18 个插件覆盖文件、网络、图形、音频、数组、神经网络、学习与 GGUF `llm` 推理等。仅需 C99 编译器与 make，git clone 后 `make` 构建；提供 REPL、调试器、热重载与 VS Code 扩展。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 C99 实现、零外部依赖，构建仅需 cc/gcc/clang 与 make
- 值语义无 GC、显式 unsafe 与 C FFI，支持原生独立二进制编译（约 49 KB）
- 内置 18 个插件，含 GGUF `llm`、PyTorch 风格 `nn`、scikit-learn 风格 `learn`
-  isolates+channels 并发与死锁检测，sanitizers/TSan 全量测试套件

## 适用场景

- 编写同时跑在脚本与原生二进制下的系统程序
- 通过 FFI 与 unsafe 块操作 C 结构和动态库
- 在语言内直接调用 llm/nn/learn 插件做模型推理与训练
- 嵌入 C/C++ 或 Android/iOS 应用作为脚本引擎

## 场景标签

 · 领域:编程语言/开发工具

## 证据(README 行号)

> L3: **A fast, general-purpose and systems programming language written from scratch in pure C99.**
> L24: Lube gives you the ergonomics of a modern high-level language—no semicolons, string interpolation, closures, classe
> L36: |Plugins|Files, TCP/UDP sockets, 2D & 3D graphics + gamepads, audio, NumPy-style `array`, PyTorch-style `nn`, sciki

## 星数曲线

```mermaid
xychart-beta
    title "lubelang/lube 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-28 4 → 2027-01-02 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c87773cbafd6` · [字段定义](../../DATASET.md)*
