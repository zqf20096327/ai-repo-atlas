# yi-sudo/qwen4-langfix

⭐ 18 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/yi-sudo/qwen4-langfix) · 个人维护 · 中文 README

**免训练修正 Qwen4-35B-A3B 非英文回答中的乱入字符**

针对 Qwen4-35B-A3B 在 24 种语言回答中混入汉字、英文单词等错误文字的问题，提供基于模型自身隐含状态的 logits 修正：一个 24 语言的线性探针判断当前输出语言，按脚本类别压低该语言几乎不使用的字符。免微调、约 24 MB VRAM、无可测延迟。仅支持 SGLang（约 20 行补丁 + 一个权重文件），llama.cpp/vLLM 需另行实现；英文词混入仅部分抑制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 免训练 logits 修正：24 语言探针 + 18 脚本类别惩罚矩阵
- 繁体中文简化字泄漏从 28/30 降到 0/30，无并发延迟变化
- 仅约 24 MB VRAM，一个权重文件加 20 行 SGLang 补丁
- 附完整复现与为新模型重建修正的脚本流程

## 适用场景

- 部署 Qwen4-35B-A3B 时消除繁中回答混入简体字的问题
- 多语言服务中抑制日/韩/泰语回答混入英文单词
- 为新模型按同一方法重新拟合语言修正

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L117: Requirements: SGLang with Qwen4 support (tested on commit `b69214f35e`, PR #55182) and the RadixArk/Qwen4-35B-A3B-
> L154: - **Only for SGLang.** The correction depends on the hidden state, so it cannot be baked into GGUF weights as is. 

## 星数曲线

```mermaid
xychart-beta
    title "yi-sudo/qwen4-langfix 星数(近 12 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21"]
    y-axis "stars" 2 --> 19
    line [3, 7, 9, 11, 12, 13, 14, 15, 16, 17, 18, 18]
```

2026-12-06 3 → 2026-12-21 18（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `fb31982af2fe` · [字段定义](../../DATASET.md)*
