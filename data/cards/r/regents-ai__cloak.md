# regents-ai/cloak

⭐ 19 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/regents-ai/cloak) · [官网](https://regents.sh/cloak) · 组织维护

**隐私优先的本地 AI 桌面应用，文件问答与匿名云端推理**

开源桌面应用（macOS/Windows/Linux），在本地运行 MLX、nanoattention 与 llama.cpp 后端做离线文档问答，文件不出机器。提供三种云端路线：NEAR AI TEE 加密推理、Venice/Boundless/Surplus 私有云、经 Tor 的 zkAPI 匿名推理；启动时运行捆绑 Tor、本地提示词改写器与无网卡 Linux microVM，出站流量仅经 Tor。内置隐私资金钱包（RAILGUN、Privacy Pools、Zcash）并声明尚未完成独立安全审计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地推理：MLX（vmlx-swift）、nanoattention（Zig+Metal）、CUDA/Vulkan/Metal llama.cpp
- 三级连接安全档位（Local only / Anon only / All modes）即时生效
- 无网卡 Linux microVM + 捆绑 Tor，出站仅经 vsock 转 Tor
- SHA-256 固定校验的按需运行时包与 Apple 公证签名验证

## 适用场景

- 离线对合同等本地文档提问且不留云端痕迹
- 需要匿名、经 Tor 的云端推理通道
- 为 agent 配置隐私钱包与链上支付

## 场景标签

`文档问答` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: Cloak is an open-source desktop app for working with AI on your own computer. Ask about a document offline, send a s
> L98: |**Local only**|**Local** chat (`vmlx-swift` / `nanoattention` / `llama.cpp` + `libmtmd` vision / loopback `127.0.0
> L119: |**1. Local** (`⌘1`)|On-device (`vmlx-swift` MLX, `nanoattention` Zig+Metal, Metal/Vulkan/CUDA `llama.cpp` + `libm

## 星数曲线

```mermaid
xychart-beta
    title "regents-ai/cloak 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-26", "2027-01-02"]
    y-axis "stars" 3 --> 20
    line [4, 5, 6, 9, 10, 12, 14, 16, 17, 18, 19, 19]
```

2026-12-03 4 → 2027-01-02 19（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f51d9ca38d41` · [字段定义](../../DATASET.md)*
