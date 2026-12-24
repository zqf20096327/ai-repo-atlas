# PassByYou888/LingoFuse

⭐ 21 · Pascal · MIT · 推送 2026-12-24 · [GitHub](https://github.com/PassByYou888/LingoFuse) · [官网](https://zpascal.net/platform.html) · 个人维护 · 中文 README

**跨语言分布式 RPC 地基：让多语言多机器进程直接组合协作**

零 IDL、无桩代码的跨语言 RPC 与分布式通讯底座：同机走共享内存 IPC（README 声称延迟 < 1ms），跨机走 TCP 并内置服务发现、负载均衡、FIFO 顺序保证与断线重连。核心以 Pascal 实现，经 C ABI 暴露，提供 21 种语言的第一方 FFI 绑定及代码生成器（覆盖 17/20 种语言），另支持 HTTP/JSON 桥接。TCP 默认档位加密但不启用帧完整性校验，README 要求生产环境更换默认 password 并自行追加完整性校验。单人维护，Windows 提供 32/64 位预编译库，Linux/macOS 需自行构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 零 IDL、无桩代码：任何语言的函数可被其他语言直接调用
- 21 种语言第一方 FFI 绑定，共享同一套 C ABI 与线格式
- 同机共享内存 IPC + 跨机 mesh（服务发现/负载均衡/FIFO/重连）
- TCP 默认对称加密（15 种可选算法），但不启用帧完整性校验

## 适用场景

- 让 TypeScript/Python/C++ 等多语言写成的多个 Agent 服务互相调用
- 把 GPU 节点、CPU 集群、嵌入式设备组合成统一的计算池按任务分发
- 替代为每种语言组合单独编写网关和 IDL 桩的做法

## 场景标签

 · 领域:分布式系统/跨语言通讯

## 证据(README 行号)

> L31: LingoFuse 是一个**分布式系统地基**。
> L37: - **分布式后台地基**：服务器、后台服务、AI Agent 后端、计算节点、存储节点之间如何互相发现、路由、负载均衡、断线重连、稳定会话。后台之间可以是同语言，也可以是异语言；可以同机，也可以跨机、跨 IDC。
> L48: **多应用组合**——一个系统不再是一个巨型应用，而是**多个 Agent / 多个应用 / 多个服务**的组合。写代码的 Agent、查数据的 Agent、做计算的 Agent、调硬件接口的 Agent，用不同语言写成，跑在不同

## 星数曲线

```mermaid
xychart-beta
    title "PassByYou888/LingoFuse 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-23", "2026-12-24"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-11-25 20 → 2026-12-24 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 low · 依据 README sha `bc23d6740a74` · [字段定义](../../DATASET.md)*
