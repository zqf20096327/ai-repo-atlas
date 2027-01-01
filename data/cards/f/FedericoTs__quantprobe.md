# FedericoTs/quantprobe

⭐ 95 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/FedericoTs/quantprobe) · [官网](https://federicots.github.io/quantprobe/) · 个人维护

**本地 LLM 硬件适配规划器：下载前预测 GGUF 运行速度与内存**

面向在自己机器上运行 GGUF 模型的用户，解决'这个模型在我的硬件上能否跑、多快'的问题。工作流程分六阶段：探测硬件、重建量化文件、跨 VRAM/RAM/磁盘放置、生成并启动 llama.cpp 命令、验证质量（困惑度与 KL 散度）。通过测量各层脆弱性构建层级感知量化，自带校准机制锚定预测到用户机器，并以预注册方式公开未命中的预测结果。以 Python 包发布，pip 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 下载前预测 tok/s 与内存放置方案，标注瓶颈资源
- 测量各层脆弱性后构建层级感知量化文件
- quantprobe calibrate 将预测锚定到本机实测带宽
- 生成精确 llama.cpp 命令，quantprobe auto 全自动执行

## 适用场景

- 在 16GB 内存的老电脑上判断 110B 模型能否跑起来
- 为已有 GGUF 文件选择最优量化与放置方案
- 审计本机 Ollama 实际选择的放置是否合理

## 场景标签

`模型评测` `模型量化` · 领域:评测与运维

## 证据(README 行号)

> L13: Most tools help you pick a quantization someone else built. This one **measures your model, then builds a file that
> L83: - Runs on stock llama.cpp. No custom runtime, nothing to build.

## 星数曲线

```mermaid
xychart-beta
    title "FedericoTs/quantprobe 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-18", "2026-12-23", "2026-12-25", "2026-12-30", "2027-01-01"]
    y-axis "stars" 91 --> 96
    line [93, 92, 93, 94, 95, 95]
```

2026-12-03 93 → 2027-01-01 95（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `0582ec0483c0` · [字段定义](../../DATASET.md)*
