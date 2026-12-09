# majiayu000/stealthprint

⭐ 33 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/majiayu000/stealthprint) · 个人维护 · 中文 README

**对 OpenAI 兼容端点上的匿名 LLM 做多维指纹识别的 Python 工具库**

stealthprint 是用于对匿名/隐身模型做指纹识别的可复用库：端点、模型 ID 与 API key 均显式传入，不绑定具体模型名，换模型仅需改参数。通过 tokenizer 差分、wrapper 开销、上下文阶梯、错误风格、视觉/视频、分段、truncation 等多层探针收集证据，支持自定义探针集、profile 存档与离线 match、sentinel 低价复测，并可 watch 目录新增模型与 webhook 推送。提供 CLI 与 Python API，README 明确指出匹配结果只是计数路径证据而非权重证明；目标 API 调用可能计费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多层探针体系：tokenizer/wrapper/context/errors/vision/video/segmentation/truncation 等
- profile 分层存档与离线 match，sentinel 约 25 次请求复测变更
- watch 子命令监控模型目录新增事件并支持 webhook
- CLI 输出支持 en/zh 本地化，数据键保持英文

## 适用场景

- 对匿名模型端点做 tokenizer 差分比对候选词表
- 监控 OpenRouter 等模型目录的新增发布
- 对已存档模型指纹做周期性复测以检测服务变更

## 场景标签

 · 领域:LLM 研究/安全分析

## 证据(README 行号)

> L5: A reusable library for fingerprinting stealth / anonymous models served behind
> L165: |Layer|Command|Answers|
> L149: `Δ = T(base+probe) − T(base)` cancels the chat-template constant, under the constant-overhead assumption. Local co

## 星数曲线

```mermaid
xychart-beta
    title "majiayu000/stealthprint 星数(近 2 点)"
    x-axis ["2026-11-10", "2026-12-09"]
    y-axis "stars" 32 --> 34
    line [33, 33]
```

2026-11-10 33 → 2026-12-09 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `ddd2546db761` · [字段定义](../../DATASET.md)*
