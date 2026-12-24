# santiagodaglio/model-hub

⭐ 57 · 推送 2026-12-21 · [GitHub](https://github.com/santiagodaglio/model-hub) · 组织维护

**去审查语言模型的托管中心，经 OpenAI 兼容 API 提供推理**

Abitmodels 是一个 abliterated 语言模型的聚合与服务平台：收录去除了内置拒绝行为的开放权重模型，在激活层面移除拒绝方向而非提示词补丁，通过 OpenAI 兼容的 chat completion API 提供服务，不设系统级审核层。提供从轻量到全尺寸的多种模型规格，并支持量化（GGUF）版本用于本地推理。模型行为因家族与量化方式而异，目录、定价与限流信息见其网站。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容的 drop-in chat completion API
- abliterated 权重：在激活层面移除拒绝方向
- 支持量化（GGUF）版本本地推理
- 提供多种模型规模供选择

## 适用场景

- 需要接入无拒绝过滤的文本生成 API 的开发者
- 用 GGUF 量化版本在本地设备运行推理
- 为现有 OpenAI 风格客户端无缝替换模型后端

## 场景标签

`模型网关` `模型量化` · 领域:Agent 开发

## 证据(README 行号)

> L9: Abitmodels is a hub for abliterated language models: open-weight models that have had
> L11: declining or hedging. The models are served through a simple, OpenAI-compatible API.
> L17: - Drop-in chat completion API, compatible with existing OpenAI-style clients

## 星数曲线

```mermaid
xychart-beta
    title "santiagodaglio/model-hub 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 16 --> 60
    line [19, 33, 57]
```

2026-12-21 19 → 2026-12-24 57（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `791453ae29d0` · [字段定义](../../DATASET.md)*
