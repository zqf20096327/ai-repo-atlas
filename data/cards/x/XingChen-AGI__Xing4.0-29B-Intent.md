# XingChen-AGI/Xing4.0-29B-Intent

⭐ 46 · Python · Apache-2.0 · 推送 2026-11-18 · [GitHub](https://github.com/XingChen-AGI/Xing4.0-29B-Intent) · 组织维护 · 中文 README

**Schema 引导的意图识别与结构化信息抽取模型（29B MoE，激活 4B）**

由中国电信人工智能科技有限公司基于 Xing4.0-29B-A4B 开发的 schema 引导模型，将自然语言转换为结构化结果，支持意图识别与槽位填充、命名实体识别、关系抽取、事件抽取四类任务，统一以 category + args 的 JSON 数组表示，支持中英文。通过 vLLM、SGLang 等框架部署为 OpenAI 兼容服务，配套 Python SDK 处理 schema 定义、prompt 组装、多轮对话与异步调用。附带包含约 275 万样本的开源数据集，Apache-2.0 许可。README 建议在目标数据上验证性能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四类任务统一 category + args 表示，按 schema 定义候选类别与字段
- 配套 XingIntent SDK：prompt 组装、多轮输入、同步/异步调用、约束解码
- 附带 61 个公开数据集整合的开源数据集（约 275 万样本、19 域、52 语言）
- 提供中英文评测结果及 6000 样本测试集的指标口径说明

## 适用场景

- 为业务系统解析用户请求的意图与参数（如机票查询）
- 按自定义 schema 做文档信息抽取与实体/关系/事件抽取
- 为智能助手构建意图理解与请求路由能力
- 用配套数据集做意图/抽取任务的微调与评测

## 场景标签

 · 领域:自然语言处理/意图识别与信息抽取

## 证据(README 行号)

> L16: **Xing4.0-29B-Intent** is a **schema-guided model for intent recognition and structured information extraction**, d
> L22: - **Four task types, one representation**: intent recognition and slot filling, named entity recognition, relation 
> L84: For environment setup and service startup, refer to the base model's serving instructions (Chinese), which cover co

## 星数曲线

```mermaid
xychart-beta
    title "XingChen-AGI/Xing4.0-29B-Intent 星数(近 12 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-18", "2026-11-22", "2026-11-27", "2026-12-01"]
    y-axis "stars" 31 --> 47
    line [34, 35, 36, 37, 32, 40, 41, 43, 44, 45, 46, 46]
```

2026-10-29 34 → 2026-12-01 46（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `7e089ee78e93` · [字段定义](../../DATASET.md)*
