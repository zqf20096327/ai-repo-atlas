# Shanghua-Gao/RSI-Jev

⭐ 154 · HTML · MIT · 推送 2026-12-11 · [GitHub](https://github.com/Shanghua-Gao/RSI-Jev) · [官网](https://shgao.site) · 个人维护

**AI agent 自改进循环训练的 System One 决策模型与推理服务**

一个递归自改进研究循环的产物仓库：AI agents 提出假设、先注册预测再花 GPU 时间做实验、按证据替换 champion 模型，10 个版本 912 个实验连同失败记录全部公开。产出 noul/choice/score 三类 typed-decision 模型，一次前向返回各选项校准概率，不生成文本；通过 effort 参数选择早退层（16/20/32）控制延迟。提供 pip 安装、OpenAI 风格 HTTP 服务与 Python API，权重托管在 Hugging Face。基座为 Qwen3.5/Qwen3.8 系列。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一次前向输出校准概率的 typed-decision 模型（noul/choice/score），不生成文本
- effort 参数按请求难度选择 16/20/32 层早退，auto 模式自动截停
- 10 个版本 75 天内发布，全部实验（含失败）以 EXPLORE.md 公开
- 服务端兼容 Jev API，现有 Jev 客户端改 base URL 即可用

## 适用场景

- 对文档、对话或图像做是/否、多选一或量规打分的判定
- 低延迟场景下的意图识别与路由决策
- 复现或审计自改进循环中每个版本的训练与评估记录

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  A recursively self-improving research loop that builds
> L17: AI agents propose the hypotheses, register their predictions before spending GPU time, run the
> L33: or an image. One forward pass returns a calibrated probability for every option. Nothing is

## 星数曲线

```mermaid
xychart-beta
    title "Shanghua-Gao/RSI-Jev 星数(近 13 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 138 --> 155
    line [139, 140, 141, 142, 145, 147, 149, 150, 151, 152, 153, 154, 154]
```

2026-11-19 139 → 2026-12-18 154（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `cce69cbf3f5c` · [字段定义](../../DATASET.md)*
