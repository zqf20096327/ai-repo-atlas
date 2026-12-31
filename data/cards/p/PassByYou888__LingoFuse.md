# PassByYou888/LingoFuse

⭐ 22 · Pascal · MIT · 推送 2026-12-27 · [GitHub](https://github.com/PassByYou888/LingoFuse) · [官网](https://zpascal.net/platform.html) · 个人维护 · 中文 README

**给多语言分布式/AI Agent系统用的零IDL跨语言RPC地基**

以 Pascal 实现内核、经 C ABI 暴露的分布式通讯库：提供 36 种语言的第一方 FFI 绑定（另有 PHP 经 HTTP/JSON 桥作为调用者），零 IDL、不生成桩代码、不依赖 HTTP。同机走共享内存 IPC，跨机走 TCP 网格，内置服务发现、负载均衡、FIFO 顺序与断线重连。作者自用框架 MIT 开源，单人维护，不提供业务封装与社区支持；仅 Windows 提供预编译库，Linux/macOS 需自行构建。README 将其定位为多 Agent、多硬件组合场景的通讯底座。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 36 种语言一方原生 FFI 绑定，ABI 36 种/JSON ABI 39 种目标语言
- 零 IDL、无桩代码；同机共享内存 IPC，跨机 TCP 网格
- 内置服务发现、负载均衡、FIFO 顺序保证与断线重连
- TCP 模式默认对称加密（15 种算法可选），默认档位不做帧完整性校验

## 适用场景

- 让不同语言写的多个 Agent/服务互相直接调用而不写网关和 IDL
- 把 GPU 节点、CPU 集群、嵌入式设备组合成一个分布式计算池
- 多语言团队之间做服务互通与协作

## 场景标签

 · 领域:分布式系统/跨语言通讯基础设施

## 证据(README 行号)

> L50: **多应用组合**——一个系统不再是一个巨型应用，而是**多个 Agent / 多个应用 / 多个服务**的组合。写代码的 Agent、查数据的 Agent、做计算的 Agent、调硬件接口的 Agent，用不同语言写成，跑在不同
> L226: AI 在 LingoFuse 的生态里能做很多事——读生成器源码、读踩坑记录、通过 MCP 驱动 Tools 生成器、按契约写生成代码的 App 层、写测试断言。这些是 LingoFuse 明确设计给 AI 用的能力。但 AI 
> L39: - **分布式后台地基**：服务器、后台服务、AI Agent 后端、计算节点、存储节点之间如何互相发现、路由、负载均衡、断线重连、稳定会话。后台之间可以是同语言，也可以是异语言；可以同机，也可以跨机、跨 IDC。

## 星数曲线

```mermaid
xychart-beta
    title "PassByYou888/LingoFuse 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-23", "2026-12-30", "2026-12-31"]
    y-axis "stars" 19 --> 23
    line [20, 21, 22, 22]
```

2026-12-02 20 → 2026-12-31 22（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `af2dfd827c9b` · [字段定义](../../DATASET.md)*
