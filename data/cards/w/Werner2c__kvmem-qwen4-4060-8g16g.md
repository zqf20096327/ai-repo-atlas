# Werner2c/kvmem-qwen4-4060-8g16g

⭐ 5 · JavaScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/Werner2c/kvmem-qwen4-4060-8g16g) · 个人维护 · 中文 README

**RTX 4060 8G+16G 跑 Qwen4-35B 的 KVMem 调优补丁与启动模板**

非官方的 KVMem v0.20.poly2 社区调优仓库：不含引擎与模型权重，只提供对 KVMem 三个文件的修改补丁、三档启动模板（daily-speed / agent-balanced / longdoc-quality）及完整实测数据。针对 RTX 4060 Laptop 8GB 显存 + 16GB 单通道内存的单机配置，在 Qwen4-35B-A3B GGUF 模型上给出不同上下文场景的 tok/s、TTFT 与三针召回实测，并提供监控接入与复现脚本。仅适用同类硬件，换机需改模板路径与参数。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 三档启动模板：日常极速、日常均衡（推荐默认）、长文档 256K
- 针对 8GB 显存调优：CPU 视觉、MTP3 保留、--ple-direct 直读 PLE 表
- 附完整实测数据、17 组 A/B 实验记录与可复现 tuning-kit
- 通过补丁使控制台内置模板与原生参数白名单适配本机配置

## 适用场景

- 在 8G 显存 + 16G 内存的笔记本上本地运行 Qwen4-35B-A3B
- 需要长上下文（203–252K tokens）的本地文档推理
- 复现或参考同硬件下的 llama.cpp 类引擎调优过程

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: ## 稳定 80 tok/s 最快方案（非官方调优补丁 + 模板）
> L6: > 本仓库**不包含** KVMem 完整运行包（约 1.37 GB）、第三方二进制或模型权重；只包含**对 KVMem 的修改文件、补丁、三档启动模板，以及完整调优资料**。完整引擎请从 KVMem 官方 Release 获取，再
> L81: 1. 从 KVMem v0.20.poly2 Release 下载 Windows x64 NVIDIA 包（文件名 `kvmem-v0.20.poly2-windows-x64-nvidia-gtx10-16-rtx20-30-

## 星数曲线

```mermaid
xychart-beta
    title "Werner2c/kvmem-qwen4-4060-8g16g 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-18 3 → 2026-12-31 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `851bf934c1ab` · [字段定义](../../DATASET.md)*
