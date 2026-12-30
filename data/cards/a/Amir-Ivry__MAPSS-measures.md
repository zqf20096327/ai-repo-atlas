# Amir-Ivry/MAPSS-measures

⭐ 17 · Python · MIT · 推送 2026-11-04 · [GitHub](https://github.com/Amir-Ivry/MAPSS-measures) · [官网](https://arxiv.org/abs/2509.09212v3) · 组织维护

**给源分离系统输出 PS/PM 感知评价指标的研究者工具**

MAPSS 是 ICLR 2026 发表的源分离评价指标包，对 N 路估计源与对应参考波形计算帧级 PS（感知分离）与 PM（感知匹配）两个 [0,1] 分数。输入支持 WAV/FLAC 路径、NumPy 数组与 PyTorch 张量，经单声道下混并重采样（默认 16 kHz，MERT 后端 24 kHz）。要求至少两源且不自动改变源分配，不等长信号默认拒绝。支持 wav2vec2/wavlm/hubert/mert 等表征后端，输出 CSV 与可选六面板图，带 CLI 与 Python API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 帧级 PS/PM 双指标及论文推导的置信区间（add_ci）
- 支持 wav2vec2、wavlm、hubert、mert、raw 等表征后端
- CLI 与 Python API 双入口，输出 ps/pm/confidence/summary CSV
- Windows PowerShell 与 bash 均给出命令示例

## 适用场景

- 评估语音/音乐源分离模型输出与参考的感知差异
- 对分离结果生成帧级分数曲线与置信区间图
- 用 CLI 无脚本批量计算分离指标

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: MAPSS (**Manifold-based Assessment of Perceptual Source Separation**) is an ICLR 2026
> L10: metric package for source-separation systems. It reports two complementary frame-level
> L128: Supported representations are `wav2vec2`, `wavlm`, `hubert`, their `_base` variants,

## 星数曲线

```mermaid
xychart-beta
    title "Amir-Ivry/MAPSS-measures 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-10", "2026-12-30"]
    y-axis "stars" 14 --> 18
    line [15, 17, 17]
```

2026-12-01 15 → 2026-12-30 17（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `5af4b1646fb2` · [字段定义](../../DATASET.md)*
