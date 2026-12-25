# orailnoor/orchard

⭐ 15 · Swift · MIT · 推送 2026-11-28 · [GitHub](https://github.com/orailnoor/orchard) · 个人维护

**把一个 LLM 跨 Mac/iPhone/iPad 组成单系统运行**

基于 llama.cpp RPC 后端的分布式推理方案：Mac 作为 master 持有大部分模型层并通过 llama-server 提供 OpenAI 兼容 API，iPhone/iPad 作为 worker 在自身 Metal GPU 上运行其余层，通过 Bonjour 发现设备、Wi-Fi/USB-C 连接、QR 码配对。内置按带宽与空闲内存分配层的 planner、n-gram 投机解码、每个设备的聊天页。当前为早期状态，RPC 无鉴权，需在可信网络使用，配对白名单尚未实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- Mac master + iPhone/iPad worker 的层级切分推理，输出层保留在 master
- OpenAI 兼容 API（llama-server /v1/chat/completions）
- USB-C/QR 码/Bonjour 多种设备发现与配对机制
- n-gram 投机解码，代码编辑类任务速度提升

## 适用场景

- 在内存不足以单独装下模型的 Mac 上跨设备运行更大的 GGUF 模型
- 局域网内从 iPhone/iPad 通过 OpenAI 兼容客户端调用 Mac 上的模型
- 把随身携带的 iOS 设备 GPU 纳入推理集群

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Run one LLM across your Mac, iPad and iPhone as a single system, and use it
> L6: The Mac is the master. It holds most of the model and serves an
> L129: - **One engine everywhere.** macOS and iOS use the same GGUF files and

## 星数曲线

```mermaid
xychart-beta
    title "orailnoor/orchard 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-14", "2026-12-25"]
    y-axis "stars" 7 --> 16
    line [8, 11, 12, 13, 14, 15, 15]
```

2026-12-02 8 → 2026-12-25 15（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `bd04fa534b38` · [字段定义](../../DATASET.md)*
