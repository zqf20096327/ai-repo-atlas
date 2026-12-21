# trademav/ramdeck-core-public

⭐ 73 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/trademav/ramdeck-core-public) · [官网](https://ramdeck.com) · 组织维护

**把多设备内存/GPU 池化为本地 AI 推理集群的节点代理参考实现**

RAMDeck 商业产品的公开参考快照：包含贡献节点代理与 RPC worker 的底层实现，节点代理默认监管本地 ggml-rpc-server 并暴露标准 llama.cpp RPC 端点，用于在局域网内共享内存与算力。发布目的是让支持者、企业团队与安全审计者在部署前审查设备上的运行行为（网络套接字、进程执行、张量卸载机制）。商业编排功能（零配置协调发现、自动层放置、Web 面板、安装器）不在本仓库内，需通过 ramdeck.com 获取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 节点代理与 RPC worker 生命周期的源码参考快照（v0.9）
- 默认监管本地 ggml-rpc-server 并暴露 llama.cpp RPC 端点
- 附带 RPC 推理连通性验证脚本（9MB 测试模型）
- Apache 2.0 + Commons Clause 的源可用许可

## 适用场景

- 部署前审计节点代理在本地设备的网络与进程行为
- 验证 ggml/llama.cpp RPC 张量卸载连通性
- 评估跨设备内存池化的协议实现

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: This repository is a **public reference snapshot** of the contributor node-agent and RPC worker plumbing used in th
> L14: > **Important:** This repository is **not** a standalone DIY cluster orchestration suite, nor is it an open-source 
> L55: By default, the node agent supervises a local `ggml-rpc-server` on local GPU and CPU RPC ports, and exposes standar

## 星数曲线

```mermaid
xychart-beta
    title "trademav/ramdeck-core-public 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-29", "2026-12-03", "2026-12-18", "2026-12-21"]
    y-axis "stars" 70 --> 74
    line [72, 71, 72, 73, 73]
```

2026-11-22 72 → 2026-12-21 73（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `d742a46e7e85` · [字段定义](../../DATASET.md)*
