# WasmEdge/WasmEdge

⭐ 10,879 · C++ · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/WasmEdge/WasmEdge) · [官网](https://WasmEdge.org) · 组织维护 · 中文 README

**面向云原生与边缘场景的轻量级 WebAssembly 运行时**

WasmEdge 是 CNCF 官方沙箱项目，为 WebAssembly 字节码提供定义良好的执行沙箱，隔离文件系统、套接字、环境变量、进程等操作系统资源与内存空间。可运行 C/C++、Rust、Swift、AssemblyScript、Kotlin 编译的 Wasm 程序，也支持在沙箱中运行 JavaScript（含 ES6/CJS/NPM 模块），并提供网络套接字、数据库驱动及 AI 扩展。典型用途是在 SaaS、软件定义汽车、边缘节点、区块链节点中安全执行用户或社区贡献的插件代码；可从 CLI 启动、嵌入 Go/Rust/C 宿主应用，或经容器工具与 Kubernetes 编排。README 注明运行时尚不支持线程安全。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CNCF 官方沙箱项目的 WebAssembly 运行时
- 支持多语言编译的 Wasm 程序与沙箱内 JavaScript（含 NPM 模块）
- 提供云原生/边缘扩展：网络套接字、Postgres/MySQL 驱动、AI 扩展
- 可嵌入 Go/Rust/C 宿主进程，支持容器工具与 Kubernetes 编排

## 适用场景

- 在 SaaS 或边缘节点中安全运行第三方贡献的插件函数
- 以容器或微服务（Dapr）方式部署 Wasm 应用
- 在软件产品中为外部开发者提供可扩展的嵌入函数机制
- 在区块链节点或智能设备上执行 Wasm 程序

## 场景标签

 · 领域:云原生/边缘计算基础设施

## 证据(README 行号)

> L7: WasmEdge is a lightweight, high-performance, and extensible WebAssembly runtime. It is the fastest Wasm VM. WasmEdge
> L37: WasmEdge supports all standard WebAssembly features and many proposed extensions. It also supports a number of exte
> L26: The WasmEdge Runtime provides a well-defined execution sandbox for its contained WebAssembly bytecode program. The 

## 星数曲线

```mermaid
xychart-beta
    title "WasmEdge/WasmEdge 星数(近 22 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05"]
    y-axis "stars" 10840 --> 10882
    line [10849, 10843, 10855, 10856, 10855, 10854, 10855, 10857, 10858, 10859, 10861, 10863, 10865, 10866, 10865, 10868, 10871, 10873, 10875, 10878, 10877, 10879]
```

2026-11-02 10,849 → 2026-12-05 10,879（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `2b5b4c75808d` · [字段定义](../../DATASET.md)*
