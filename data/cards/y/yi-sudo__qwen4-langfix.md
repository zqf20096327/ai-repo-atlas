# yi-sudo/qwen4-langfix

⭐ 19 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/yi-sudo/qwen4-langfix) · 个人维护

**修复 Qwen4-35B-A3B 非英文回答混入异种文字的 SGLang 补丁**

针对 Qwen4-35B-A3B 在非英文回答中混入简体字、英文单词等问题给出的免训练修正：用线性探针从最终隐层状态判定当前输出语言（30 种），据置信度门控对 logits 施加语言条件惩罚，压低该语言几乎不使用的文字。实现为一个 30 MB 权重文件加约 40 行 SGLang 补丁，占用约 32 MB 显存，另有 Basalt 移植版。附带评分脚本、评测原始结果，并逐一复测了社区其他 workaround 的测试设计。README 注明泰语/德语中的英文单词、俄语西里尔-拉丁粘连词等场景仍非其适用范围。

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

- 语言条件 logits 修正：30 语言探针 + 置信度门控，免微调
- 一个 30 MB 文件加约 40 行 SGLang 补丁，约 32 MB 显存开销
- 给出 7+8 语言泄漏测试、GSM8K、困惑度、吞吐等多组对照数据
- 复测社区 workaround（system prompt、LoRA、采样器等）并说明各自适用边界

## 适用场景

- 部署 Qwen4-35B-A3B 时抑制繁中回答混入简体字
- 日/韩/俄/德等语言回答中压低混入的汉字或英文词
- 在 SGLang 上做推理时保持输出文字与目标语言一致

## 场景标签

 · 领域:LLM 推理/多语言输出修正

## 证据(README 行号)

> L1: # qwen4-langfix
> L25: The fix needs no fine-tuning. It is one 30 MB file plus a 40-line SGLang patch and uses about 32 MB of VRAM. A port
> L75: #### Speed (SGLang)

## 星数曲线

```mermaid
xychart-beta
    title "yi-sudo/qwen4-langfix 星数(近 13 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 20
    line [3, 7, 9, 11, 12, 13, 14, 15, 16, 17, 18, 19, 19]
```

2026-12-06 3 → 2026-12-31 19（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `d3c70e4aff5f` · [字段定义](../../DATASET.md)*
