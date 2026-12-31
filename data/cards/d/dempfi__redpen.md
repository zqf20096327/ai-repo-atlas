# dempfi/redpen

⭐ 13 · JavaScript · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/dempfi/redpen) · [官网](https://huggingface.co/dempfi/redpen-slop-11m) · 个人维护

**SillyTavern 用户的 LLM 回复去 slop 工具：本地分类器只删不写**

以 SillyTavern 扩展或 OpenAI 兼容代理形式运行的文本清理工具：内置 Redpen Slop 11M（11M 参数 token 分类器，44 MB），在浏览器或 SillyTavern 服务器本地推理，对模型回复做两类删除——整句删（大部分为 slop 的句子）与从句尾部修剪，置信度默认 0.95 才执行，且单次回复删除量有 30% 上限。只删不改写、不调用 LLM、不碰用户自己的消息与问候语。代理方式支持 JanitorAI 等任何 OpenAI chat API 前端，API key 仅透传不存储。仅支持英文，训练数据为虚构/角色扮演文本。扩展 AGPL-3.0，模型权重 CC BY-NC 4.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11M 参数 token 分类器在浏览器或服务器本地运行，文本不出本机
- 只删除不重写，保留原文并支持一键恢复被删消息
- 代理模式兼容 JanitorAI 等任何 OpenAI chat API 前端
- 置信度阈值、删除比例上限、对话保护等多项可调设置

## 适用场景

- SillyTavern 角色扮演时自动删除模型回复中的套话描写
- JanitorAI 通过自定义代理获得清理后的回复
- 在手机/平板上让服务器端跑模型以节省设备算力

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: Redpen reads every reply your model writes and cuts the slop out of it before you see it. It works in SillyTavern as
> L11: The model behind it is Redpen Slop 11M, an 11M-parameter token classifier. It runs on your own machine, in the brow
> L40: JanitorAI has no extensions, but it lets you point a chat at a custom proxy. Redpen ships a small proxy that sits b

## 星数曲线

```mermaid
xychart-beta
    title "dempfi/redpen 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-23", "2026-12-30", "2026-12-31"]
    y-axis "stars" 4 --> 14
    line [5, 6, 7, 8, 9, 10, 11, 12, 13, 13]
```

2026-12-02 5 → 2026-12-31 13（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `e426f1276ee5` · [字段定义](../../DATASET.md)*
