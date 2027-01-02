# Integuru-AI/Integuru

⭐ 4,812 · Python · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/Integuru-AI/Integuru) · [官网](https://integuru.com) · 组织维护

**由浏览器网络请求自动生成平台 API 集成代码的 v0 原型**

已归档的 2024 研究原型：用户通过脚本录制浏览器网络请求（.har）与 cookies，并用提示词描述目标操作，Agent 分析请求间依赖并构建依赖图，最终输出调用平台内部端点的可运行 Python 代码。运行依赖 OpenAI API key（建议 o1-mini 及以上），通过 poetry 安装，支持 Jupyter Notebook 使用；README 明确声明该仓库不再维护，现行产品为 integuru.com 的 npm CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 从 .har 网络请求构建请求依赖图并逐节点转为可运行函数
- 输入 cookies/认证令牌后生成可复现目标操作的 Python 代码
- 图生成推荐 gpt-4o（函数调用），代码生成自动切换 o1-preview

## 适用场景

- 为没有开放 API 的平台逆向工程内部端点并生成集成代码
- 下载公用事业账单等需要多请求依赖链的操作
- 研究基于网络请求录制的 Agent 代码生成方法

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L29: You use ```create_har.py``` to generate a file containing all browser network requests, a file with the cookies, an
> L3: > **Looking for Integuru? This repo is not the current product.** It is the original 2024 research prototype, kept f
> L63: 1. Set up your OpenAI API Keys and add the `OPENAI_API_KEY` environment variable. (We recommend using an account wi

## 星数曲线

```mermaid
xychart-beta
    title "Integuru-AI/Integuru 星数(近 16 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4801 --> 4813
    line [4802, 4804, 4803, 4804, 4805, 4806, 4808, 4809, 4810, 4811, 4810, 4809, 4810, 4811, 4812, 4812]
```

2026-12-04 4,802 → 2027-01-02 4,812（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b063ab953c03` · [字段定义](../../DATASET.md)*
