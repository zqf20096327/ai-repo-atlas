# trademav/ramdeck-core-public

⭐ 72 · Python · Apache-2.0 · 推送 2026-10-26 · [GitHub](https://github.com/trademav/ramdeck-core-public) · [官网](https://ramdeck.com) · 组织维护

**帮助开发者审计 RAMDeck 节点代理：跨设备池化内存的本地 AI 集群**

RAMDeck 商业产品的公共参考快照（v0.9），包含贡献节点代理与 RPC 工作器生命周期代码，供出资者、企业团队与安全审计者检查设备上运行的联网、进程执行与张量卸载机制。README 明确指出这不是独立的 DIY 集群编排套件：零配置发现、自动模型分层、内存池化与 Web 仪表盘均为商业产品专有；快照仅含最小协议钩子与模拟接口，诊断模块依赖 POSIX 进程 API，无法在 Windows 导入。通过手动搭建 Python 环境运行，支持社区 issue 反馈。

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

- 节点代理监督本地 ggml-rpc-server，暴露 llama.cpp 标准 RPC 端点（GPU 50052/CPU 50053）
- Apache 2.0 + Commons Clause 源码可用快照，可审计、可非商业研究
- 附带 test_rpc_inference.sh 脚本验证张量卸载连通性

## 适用场景

- 在部署前审计节点代理的开放端口与进程行为
- 在隔离环境中验证 ggml-rpc 张量卸载连通性
- 基于旧设备内存构建本地 LLM 推理集群

## 场景标签

 · 领域:本地 AI 基础设施/分布式推理

## 证据(README 行号)

> L10: This repository is a **public reference snapshot** of the contributor node-agent and RPC worker plumbing used in th
> L14: > **Important:** This repository is **not** a standalone DIY cluster orchestration suite, nor is it an open-source 
> L55: By default, the node agent supervises a local `ggml-rpc-server` on ports `50052` (GPU) and `50053` (CPU), and expos

## 星数曲线

```mermaid
xychart-beta
    title "trademav/ramdeck-core-public 星数(近 9 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-16", "2026-11-29", "2026-12-03", "2026-12-05"]
    y-axis "stars" 61 --> 73
    line [67, 62, 69, 70, 71, 72, 71, 72, 72]
```

2026-11-02 67 → 2026-12-05 72（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `01ccca07cbd9` · [字段定义](../../DATASET.md)*
