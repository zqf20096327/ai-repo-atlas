# Hellisotherpeople/llm_steer-oobabooga

⭐ 46 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/Hellisotherpeople/llm_steer-oobabooga) · 个人维护

**oobabooga webui 扩展：用转向向量控制 LLM 输出主题与风格**

oobabooga text-generation-webui 的扩展插件，基于 llm_steer 库实现激活工程：向指定 Transformer 层注入 steering vector，将模型输出导向或偏离特定主题、风格或行为。用户在界面中设置层索引、系数与转向文本来构建向量，可叠加多个向量、查看激活向量并一键重置；负系数可做反向转向，且不占用上下文窗口 token。限制：仅支持 Transformers 后端加载的模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过转向向量在不修改权重的情况下改变模型输出
- 支持叠加多个向量与负系数反向转向
- 不占用上下文窗口/system prompt token
- 可指定注入层（如 Mistral-7B 的 32 层之一）

## 适用场景

- 在 oobabooga 界面中把模型输出导向特定主题或风格
- 做个性化、风格控制与对齐相关的实验
- 用负系数抑制模型某些行为

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L2: Steer LLM outputs toward (or away from) specific topics, styles, or behaviors using activation engineering / steerin
> L4: Built on `llm_steer` by @Mihaiii.

## 星数曲线

```mermaid
xychart-beta
    title "Hellisotherpeople/llm_steer-oobabooga 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 45 --> 47
    line [46, 46]
```

2026-12-21 46 → 2026-12-22 46（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `54fd56bc0adf` · [字段定义](../../DATASET.md)*
