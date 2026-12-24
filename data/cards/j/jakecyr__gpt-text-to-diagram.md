# jakecyr/gpt-text-to-diagram

⭐ 17 · TypeScript · 推送 2026-12-19 · [GitHub](https://github.com/jakecyr/gpt-text-to-diagram) · 个人维护

**用 GPT 模型从文本描述生成软件设计图**

一个 Node.js CLI 工具：接收软件系统或其他实体的文字描述，调用 OpenAI GPT 模型生成设计图图片或 PDF。安装后需设置 OPENAI_KEY 环境变量或用 -k 参数传入密钥，generate 命令支持指定输出文件、温度（-t）与 token 上限（-c）等参数，README 附带 Web 应用架构描述生成设计图的示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从自然语言描述生成设计图图片或 PDF
- npm 安装的 CLI 工具，generate 命令支持温度与 token 参数
- 密钥可通过环境变量 OPENAI_KEY 或 -k 参数配置

## 适用场景

- 把系统实体的文字描述转成架构设计图
- 快速生成 Web 应用等软件系统的示意图输出为 PNG
- 通过调整温度与 token 参数控制生成结果

## 场景标签

`代码生成` `图像生成` · 领域:编码与开发

## 证据(README 行号)

> L3: Using OpenAI GPT models, from a description of a software system or other entity diagram, generate a design diagram 
> L11: 1. Set the `OPENAI_KEY` environment variable or pass the key into the `generate` command with the `-k` flag.

## 星数曲线

```mermaid
xychart-beta
    title "jakecyr/gpt-text-to-diagram 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-24"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-21 17 → 2026-12-24 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `b6ee8130f6b0` · [字段定义](../../DATASET.md)*
