# thisis-Blake/gguf-cassette

⭐ 22 · Python · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/thisis-Blake/gguf-cassette) · [官网](https://doi.org/10.5281/zenodo.25690885) · 个人维护

**为量化 MoE GGUF 模型提供 34MB 可逆专家槽位补丁与实时路由调节**

以 .qwen4pt 格式（33.6MB）覆写 Qwen4-35B-A3B GGUF 文件中 16 个低频路由专家槽位：补丁以原生量化格式存储，应用仅为字节区间写入，无需重新量化；推理图不变，解码速度为原文件的 0.95–1.01 倍；提供撤销文件可按 SHA-256 精确还原，不相交槽位的补丁可叠加。附 150KB 的 rank-1 路由 LoRA 拨盘，可在 llama-server 运行中按请求调整路由分数。当前仅支持一种模型与量化组合（UD-Q4_K_XL），CLI 在 Linux 上测试。首个应用场景是数学/编码推理输出的缩短，通过多阶段自蒸馏训练，预注册对比研究显示与同尺寸 LoRA 在压缩效果上无显著胜负。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零重量化的字节区间写入补丁，附撤销文件可精确还原原文件
- 不相交槽位的补丁可叠加，槽位冲突在写入前被拒绝
- 150KB 路由拨盘在 llama-server 中实时调整专家触发频率
- 与同尺寸 LoRA 的预注册对比研究及服务开销测量

## 适用场景

- 在不改变量化与推理速度的前提下替换 MoE 模型的少量专家
- 缩短量化模型的推理输出长度并按请求调节
- 需要可随时还原原模型文件的实验环境

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: **A bit-reversible, zero-requantization slot-patch format for sparse MoE GGUF models**
> L5: A cassette (`.qwen4pt`, 33.6 MB) overwrites 16 rarely used routed experts of `Qwen4-35B-A3B` inside a standard GGUF 
> L12: The first two demos shorten reasoning: a **math** cassette and a **coding** cassette, each trained by multi-stage s

## 星数曲线

```mermaid
xychart-beta
    title "thisis-Blake/gguf-cassette 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 15 --> 22
    line [16, 17, 21, 21]
```

2026-12-30 16 → 2027-01-02 21（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `a51f95f851c4` · [字段定义](../../DATASET.md)*
