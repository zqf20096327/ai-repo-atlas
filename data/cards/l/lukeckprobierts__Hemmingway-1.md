# lukeckprobierts/Hemmingway-1

⭐ 49 · NOASSERTION · 推送 2026-12-13 · [GitHub](https://github.com/lukeckprobierts/Hemmingway-1) · [官网](https://hemmingway.io) · 组织维护

**面向个人写作场景的 27B 开放权重语言模型**

Hemmingway-1 是一个 27B 参数的开放权重语言模型，基于 Qwen3.8-27B 构建，上下文窗口 262,144 tokens，定位为生成日常消息、邮件等实际写作文本，直接输出正文而不附选项与说明。提供权重下载、托管 API（OpenAI 兼容端点）与桌面/网页写作套件；可用 vLLM 或 transformers 本地运行。许可为 CC BY-NC 4.0，非商业免费，商业使用需另行协议；以英文为主，README 提醒不用于医疗、法律、财务决策。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 27B 参数、262,144 tokens 上下文的开放权重模型
- 提供 OpenAI 兼容的托管 API 端点与新用户免费额度
- 可用 vLLM serve 或 transformers 本地运行
- 自带基准自评并在文中声明为自制基准

## 适用场景

- 生成日常消息、邮件等短篇实用文本
- 本地部署后做创意写作与角色扮演
- 通过 API 接入写作类应用

## 场景标签

`AI 写作` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L3: **The AI that writes like a person.** 27B parameters, open weights, free for non-commercial use.
> L87: vllm serve Altworld/Hemmingway-1 --max-model-len 262144
> L100: |Built on|Qwen3.8-27B|

## 星数曲线

```mermaid
xychart-beta
    title "lukeckprobierts/Hemmingway-1 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-25", "2026-12-19"]
    y-axis "stars" 46 --> 50
    line [47, 48, 49, 49]
```

2026-11-20 47 → 2026-12-19 49（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `1eef2994af66` · [字段定义](../../DATASET.md)*
