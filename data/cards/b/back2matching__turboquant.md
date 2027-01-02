# back2matching/turboquant

⭐ 46 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/back2matching/turboquant) · [官网](https://pypi.org/project/turboquant/) · 个人维护

**为 LLM 推理压缩 KV cache、节省 VRAM 的 Python 库**

实现 Google TurboQuant 算法（ICLR 2026）的独立开源实现，对 HuggingFace 模型的 KV cache 做无需训练数据、无需校准的 3-4 位量化；采用随机旋转、解析最优码本与最近 128 token 保留 FP16 的残差窗口机制，并支持非对称 K/V 位宽与层自适应精度。提供 pip 安装、面向任意 HF 模型的 drop-in 接入、OpenAI 兼容推理服务器与基准脚本。README 记录了 RTX 4080 上跨 4 个模型的实测数据，并明确标注短上下文可能更慢、StableLM 上 VRAM 反而增加等限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对任意 HuggingFace 模型 drop-in 接入的 KV cache 4 位量化，无需训练数据与校准
- 内置 OpenAI 兼容推理服务器 turboquant-server
- 提供 RTX 4080 上 4 个模型、45 个数据点的可复现基准脚本
- 残差窗口保留最近 128 token 全精度，支持层自适应精度与 K/V 非对称位宽

## 适用场景

- 在 VRAM 受限 GPU 上跑 8K+ 长上下文推理
- 多用户服务场景下在内存中容纳更多 KV cache
- 通过释放 KV cache 占用的 VRAM 来运行更大的模型

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L28: TurboQuant compresses the cache to 4 bits (from 16) using Google's TurboQuant algorithm (ICLR 2026). No training da
> L57: TurboQuant ships with an OpenAI-compatible inference server. Point any OpenAI client at it.

## 星数曲线

```mermaid
xychart-beta
    title "back2matching/turboquant 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 45 --> 47
    line [46, 46]
```

2026-12-04 46 → 2027-01-02 46（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `bebf57f5aec9` · [字段定义](../../DATASET.md)*
