# majiayu000/stealthprint

⭐ 33 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/majiayu000/stealthprint) · 个人维护 · 中文 README

**对 OpenAI 兼容端点上的匿名模型做多维指纹识别的 Python 工具**

以库和 CLI 形式提供的模型指纹识别工具包：针对任意 OpenAI 兼容端点背后的隐匿/匿名模型，通过 tokenizer 差分、聊天模板开销、上下文长度阶梯、错误文本、视觉/视频模态等多层探针收集证据，输出带稳定英文键的 JSON 结果并存档为可复现的静态调查网站。端点、模型 ID 与 API key 均显式传入，不绑定具体模型名；附带目录监控（watch）在 OpenRouter 等目录中发现新增模型并推送 webhook。目标 API 调用可能产生计费，且匹配结果是对计数路径的证据而非对模型权重的证明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12+ 层探针（tokenizer/wrapper/context/errors/vision/video 等）生成多维指纹
- watch 子命令监控模型目录变更，回测 180 份 OpenRouter 历史目录提前中位 7 天发现隐匿发布
- profile 保存与 sentinel 复测，区分 unchanged/changed/unverifiable 并以退出码传递结果
- 内置覆盖中、日、韩、泰、俄等 12+ 语言的自定义探针集，CLI 支持 en/zh 本地化

## 适用场景

- 识别某个 OpenAI 兼容 API 背后的隐匿模型可能对应的开源词表
- 监控模型目录中新增/下线的模型 ID 并自动推送事件
- 为模型溯源调查构建可复现的证据档案网站
- 用本地 tokenizer 文件零 API 成本地对比候选词表

## 场景标签

`模型评测` `LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: A reusable library for fingerprinting stealth / anonymous models served behind
> L6: any OpenAI-compatible endpoint. The library is **bound to no model name** —
> L171: |Layer|Command|Answers|

## 星数曲线

```mermaid
xychart-beta
    title "majiayu000/stealthprint 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 32 --> 34
    line [33, 33]
```

2026-11-20 33 → 2026-12-19 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2b04d0df5824` · [字段定义](../../DATASET.md)*
