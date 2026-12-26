# PassByYou888/LingoFuse

⭐ 21 · Pascal · MIT · 推送 2026-12-25 · [GitHub](https://github.com/PassByYou888/LingoFuse) · [官网](https://zpascal.net/platform.html) · 个人维护 · 中文 README

**面向分布式/多语言团队的零 IDL 跨语言 RPC 与 IPC 地基**

LingoFuse 是一个分布式通讯底座：不写 IDL、不生成桩代码、不依赖 HTTP，任何语言写的函数可被其他语言直接调用。同机通过共享内存 IPC（声称延迟<1ms），跨机走 TCP 并内置服务发现、负载均衡、FIFO 顺序保证与断线重连；传输支持对称加密（15 种算法可选，默认档位不启用帧完整性校验）。核心引擎以 Pascal 实现，通过 C ABI 对 26/36 种语言提供原生 FFI 绑定，JSON ABI 工具覆盖 29/39 种目标语言（含浏览器 JS/PHP/Delphi）。Binary/ 仅提供 Windows 预编译库，Linux/macOS 需自行构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零 IDL、无桩代码的强类型跨语言调用
- 同机共享内存 IPC + 跨机网格（服务发现/负载均衡/FIFO/重连）
- 26 种语言原生 FFI 绑定共享同一套 C ABI 与线格式
- JSON ABI 代码生成器覆盖 29 种目标语言（含浏览器 JS/PHP/Delphi）

## 适用场景

- 让多种语言写成的 Agent/服务互相调用并组合成一个系统
- 把 GPU 节点、CPU 集群、嵌入式设备组合成统一计算池
- 替换 gRPC/REST 场景下的 IDL 与桩代码维护工作
- 同机进程间低延迟函数调用（共享内存 IPC）

## 场景标签

 · 领域:分布式系统/跨语言通讯基础设施

## 证据(README 行号)

> L43: - **分布式后台地基**：服务器、后台服务、AI Agent 后端、计算节点、存储节点之间如何互相发现、路由、负载均衡、断线重连、稳定会话。后台之间可以是同语言，也可以是异语言；可以同机，也可以跨机、跨 IDC。
> L54: **多应用组合**——一个系统不再是一个巨型应用，而是**多个 Agent / 多个应用 / 多个服务**的组合。写代码的 Agent、查数据的 Agent、做计算的 Agent、调硬件接口的 Agent，用不同语言写成，跑在不同
> L199: - **零 IDL 的强类型调用**：C++ 声明 `int Add(int a, int b)`，C# / Rust / Swift / Java 都能直接 `Add(1, 2)`，不需要 `.proto`、不需要生成桩。

## 星数曲线

```mermaid
xychart-beta
    title "PassByYou888/LingoFuse 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-23", "2026-12-26"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-11-27 20 → 2026-12-26 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `69f439260520` · [字段定义](../../DATASET.md)*
