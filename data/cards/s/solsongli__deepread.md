# solsongli/deepread

⭐ 18 · JavaScript · AGPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/solsongli/deepread) · [官网](https://github.com/Lsy-aia/deepread/releases/latest) · 个人维护 · 中文 README

**Zotero 论文精读插件：1:1 对照翻译与原文定位**

面向 Zotero 7–10 的插件，为学术论文阅读提供原版 1:1 对照翻译、逐段 AI 摘要与讲解、图表读图步骤、阅读问题、AI 对话与速读卡等功能，译文和要点均定位回原文位置。用户自带 API Key 调用大模型（内置多家服务预设，支持 OpenAI 兼容接口），PDF 解析默认用内置文字层，可选 GROBID Docker 服务或 MinerU API。无账号订阅要求，扫描版 PDF 无文字层时精读不可用。安装方式为从 Releases 下载 xpi，也可用 npm 自行构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原版 1:1 对照翻译，译文按原栏宽、页码与段落位置排版
- 逐段 AI 讲解、要点标签与图表读图步骤，点击可回到原文
- 支持任意 OpenAI 兼容接口，内置 8 个服务预设含本地 Ollama
- 四种 PDF 解析方式，内置文字层离线免费

## 适用场景

- 阅读英文论文时逐段获得中文对照翻译与讲解
- 精读时核对图表证据并记录自己的理解笔记
- 通过阅读问题与自测准备复现或方法梳理

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: DeepRead 是一个免费、开源、独立维护的 Zotero AI 阅读插件，支持 Zotero 7–10，可直接安装到官方 Zotero。它提供段落讲解、原版 1:1 对照翻译、图表证据笔记、阅读问题与原文定位：
> L69: 任何 OpenAI 兼容接口都可以用。插件内置了以下服务的预设：

## 星数曲线

```mermaid
xychart-beta
    title "solsongli/deepread 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-05", "2026-12-26"]
    y-axis "stars" 15 --> 19
    line [16, 17, 18, 18]
```

2026-11-27 16 → 2026-12-26 18（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `f6bb78f4525a` · [字段定义](../../DATASET.md)*
