# eunomia-bpf/MCPtrace

⭐ 79 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/eunomia-bpf/MCPtrace) · 组织维护

**面向 AI 助手的 bpftrace MCP 服务器，用自然语言追踪 Linux 内核**

以 Rust（rmcp crate）实现的 MCP 服务器，通过 stdio 将 bpftrace 内核追踪能力暴露给 MCP 客户端：提供 probe 枚举与过滤、内核追踪能力探测（helper/map/probe 类型）、执行 bpftrace 脚本并异步取回结果。面向希望以自然语言调试内核、无需 eBPF 专长的用户。服务器经认证网关执行追踪，AI 不直接获得 root；需 sudo 供 bpftrace 使用，执行上限 60 秒、10k 行缓冲，无实时流式输出与持久化存储。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 list_probes/bpf_info/exec_program/get_result 等 MCP 工具
- 异步执行长时追踪并轮询取回结果
- 自动探测内核支持的 helper、map 与 probe 类型
- 经网关与认证执行，AI 不直接持有 root

## 适用场景

- 用自然语言让 AI 生成 bpftrace 脚本追踪系统调用与慢磁盘操作
- 定位生产环境中间歇出现的性能瓶颈
- 排查内核安全问题并监控文件打开行为

## 场景标签

 · 领域:系统运维/内核调试工具

## 证据(README 行号)

> L3: A minimal MCP (Model Context Protocol) server that provides AI assistants with access to bpftrace kernel tracing cap
> L5: **Now implemented in Rust** using the `rmcp` crate for better performance and type safety. The Python implementation

## 星数曲线

```mermaid
xychart-beta
    title "eunomia-bpf/MCPtrace 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-12-07", "2026-12-09", "2026-12-19"]
    y-axis "stars" 75 --> 80
    line [76, 77, 78, 79, 79]
```

2026-11-20 76 → 2026-12-19 79（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7ef14647224f` · [字段定义](../../DATASET.md)*
