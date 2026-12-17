# moudrkat/brainscope

⭐ 58 · Python · MIT · 推送 2026-11-16 · [GitHub](https://github.com/moudrkat/brainscope) · 个人维护

**给 LLM 开发者的 OpenAI 兼容服务器：实时观察残差流并可转向**

以 OpenAI 兼容聊天服务器的形式加载任意 Hugging Face 模型，应用无需改代码即可把 base_url 指向它；每次生成的逐 token、逐层残差流活动流式呈现到浏览器，包括 logit lens、tuned lens、J-lens 读出、注意力热图与神经元级视图。支持从对比对提取方向做逐请求转向、instruction-hierarchy 转向（V-Steer）、激活探针与生成轨迹回放。定位为测量仪器，自述不包含科学结论，实验仍在进行中；无鉴权机制，需自行注意端口暴露。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- OpenAI 兼容 /v1 端点，应用改一行 base_url 即可接入并观察真实流量
- logit lens / tuned lens / J-lens 多种逐层读出与逐头注意力可视化
- 逐请求激活转向：滑块驱动、tag 策略，兼容 hotwire-vllm 转向规范并可导出
- 线性激活探针按 token 筛查，带 holdout AUC 与自动触发全量观测

## 适用场景

- 调试自己应用的 LLM 流量，逐层观察答案在何时成形
- 对模型行为做转向实验并 A/B 对比注意力变化
- 审计模型中是否烘焙了隐性人格或指令层级冲突

## 场景标签

`推理引擎` `LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L13: An OpenAI-compatible chat server over any Hugging Face model with a live
> L18: > **Status: instrument.** brainscope is a measuring device — it makes a
> L53: - **Point your own app at it and watch real traffic** — no code changes:

## 星数曲线

```mermaid
xychart-beta
    title "moudrkat/brainscope 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-30", "2026-12-16", "2026-12-17"]
    y-axis "stars" 53 --> 59
    line [54, 55, 56, 57, 58, 58]
```

2026-11-18 54 → 2026-12-17 58（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `899df02003f9` · [字段定义](../../DATASET.md)*
