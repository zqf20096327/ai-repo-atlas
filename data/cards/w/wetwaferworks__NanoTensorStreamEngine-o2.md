# wetwaferworks/NanoTensorStreamEngine-o2

⭐ 4 · C · MIT · 推送 2026-12-11 · [GitHub](https://github.com/wetwaferworks/NanoTensorStreamEngine-o2) · 个人维护

**本地 LLM 流式推理引擎：模型打包后超出内存也能在本地运行**

纯 C99 实现的推理引擎，把模型压缩打包为 .nq2 格式，推理时从压缩块直接计算并流式读取权重，而非整体载入内存，使超出内存容量的模型可在本地运行，全程数据不出机器。附 nq2-quantize 打包工具、Python 聊天窗口（支持文本/图片/视频附件与 Parakeet 语音听写）与 SuperNemo 120B 引擎（专家缓存、GPU 专家流、推测解码）。README 自述为研究台而非成品，多数速度/精度数字附测量回执，Nemotron 模型权重需用户自备。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 压缩权重不经解包直接参与计算的 Dense Tensor Compute 路径
- SuperNemo 在 16 GB 内存 + 4 GB 显卡机器上流式运行 120B 模型
- 统一 4/6/8-bit 打包格式（U4/U6/U8），含 WikiText-2 与 GSM8K 测量表
- 多线程打包字节一致、Tensor Handshake 与零互斥锁设计

## 适用场景

- 在低显存显卡上本地运行超过内存容量的 LLM
- 离线环境下本地聊天与语音听写，数据不出本机
- 研究量化打包格式对模型精度与速度的影响

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: NTSE runs language models on your own computer. The model is compressed into a small packed file and streamed throug
> L15: |Little Nemo (Nemotron Nano 9B v2)|Chat on the CUDA lane at about 13 tokens per second on a 4 GB RTX 3050 Ti (real-
> L7: This is a research bench, not a finished product. The numbers below come from measurement receipts or from the code 

## 星数曲线

```mermaid
xychart-beta
    title "wetwaferworks/NanoTensorStreamEngine-o2 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-14", "2026-12-25"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-03 3 → 2026-12-25 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `04bd45719c13` · [字段定义](../../DATASET.md)*
