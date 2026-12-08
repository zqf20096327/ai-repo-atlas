# WasmEdge/WasmEdge

⭐ 10,880 · C++ · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/WasmEdge/WasmEdge) · [官网](https://WasmEdge.org) · 组织维护 · 中文 README

**云原生与边缘场景的轻量 WebAssembly 运行时**

WasmEdge 是一个 WebAssembly 运行时，为 Wasm 字节码程序提供隔离的执行沙箱，保护文件系统、套接字、环境变量与内存等操作系统资源。支持运行由 C/C++、Rust、Swift、AssemblyScript、Kotlin 编译的标准 Wasm 程序，也支持在沙箱中运行 JavaScript（含 ES6/CJS/NPM 模块），并提供网络套接字、数据库驱动及 AI 扩展。可作为进程独立启动，或嵌入 Go/Rust/C 应用内以函数形式运行，也可通过 Kubernetes、容器工具与 Dapr 管理编排。CNCF 官方沙箱项目，README 注明当前尚未线程安全。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供隔离的 Wasm 执行沙箱，支持 C/C++/Rust/Swift/AssemblyScript/Kotlin 编译的程序
- 支持在沙箱中运行 JavaScript 与 NPM 模块、Fetch API 与 SSR
- 提供面向云原生与边缘的扩展（socket、数据库驱动、AI 扩展）
- 可嵌入 Go/Rust/C 宿主应用，或由 Kubernetes/Dapr 编排

## 适用场景

- 在 SaaS 产品中安全执行用户或社区贡献的插件代码
- 在边缘节点与智能设备上运行轻量 Wasm 应用
- 以 Dapr 微服务或容器方式部署 Wasm 应用
- 在区块链节点上运行智能合约

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: WasmEdge is a lightweight, high-performance, and extensible WebAssembly runtime. It is the fastest Wasm VM. WasmEdge
> L27: The WasmEdge Runtime provides a well-defined execution sandbox for its contained WebAssembly bytecode program. The 

## 星数曲线

```mermaid
xychart-beta
    title "WasmEdge/WasmEdge 星数(近 22 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 10852 --> 10882
    line [10855, 10856, 10855, 10854, 10855, 10857, 10858, 10859, 10861, 10863, 10865, 10866, 10865, 10868, 10871, 10873, 10875, 10878, 10877, 10879, 10880, 10880]
```

2026-11-08 10,855 → 2026-12-08 10,880（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `5eaab8b6c790` · [字段定义](../../DATASET.md)*
