# LlamaToaster/LlamaToaster

⭐ 16 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/LlamaToaster/LlamaToaster) · [官网](https://llamatoaster.com) · 个人维护

**在你自己的 GPU/CPU 上测 llama.cpp 跑 GGUF 的速度与配置**

围绕「这个 GGUF 模型在我机器上跑得动吗、多快」这一问题提供两条产品线：浏览器扩展在 Hugging Face GGUF 页面上标注可放入 VRAM 的层数、需进 RAM 的部分与可承受的上下文大小，本地不发送数据；Web app 与 worker 在用户机器上运行真实 llama-server 测试，测出目标上下文下的速度并给出层数、flash attention、KV cache 与线程参数建议。附带约 400 万 GGUF 文件的 sha256 索引与可用自然语言查询的共享结果库，支持自托管或接入 llamatoaster.com。Web app 目前为 closed beta，需获批的 GitHub 账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器扩展在 HF GGUF 页面标注 VRAM/RAM 分层与上下文容量，无需账号
- worker 在本机运行真实 llama-server 测速并输出层数/flash attention/KV cache/线程建议
- sha256 索引约 400 万 GGUF 文件，共享结果库支持自然语言查询
- worker 可自托管或接入 llamatoaster.com

## 适用场景

- 下载 GGUF 前判断模型能否装进我的显存
- 为我的硬件找 llama.cpp 的层数、KV cache、线程最佳设置
- 自托管一个测速 worker 并把结果汇入共享数据库

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L10: before you download it, finds the best llama.cpp
> L20: |**Web app & worker**|Runs real `llama-server` tests on your machine: speed at the context you need, the best layer

## 星数曲线

```mermaid
xychart-beta
    title "LlamaToaster/LlamaToaster 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-30", "2027-01-02"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-12-04 15 → 2027-01-02 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `6cffc8f09924` · [字段定义](../../DATASET.md)*
