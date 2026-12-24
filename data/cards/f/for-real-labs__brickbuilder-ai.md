# for-real-labs/brickbuilder-ai

⭐ 47 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/for-real-labs/brickbuilder-ai) · [官网](https://brickbuilder.ai) · 组织维护

**文本/图片生成可搭建 LEGO 模型方案的 AI Agent 应用**

Pip 是一个接受文本与图像提示、生成可搭建 LEGO 套件的 AI Agent：用 LLM 设计模型、校验搭建结果，输出 3D 预览、搭建说明、零件清单与可下载的 LDraw 文件，支持对结果继续修改迭代。提供云端托管版（购买 credits 使用）与本地运行版；本地免费，需自备 OpenAI 或 Anthropic API key，通过 npm 安装运行，依赖 Node.js 18+ 与 Python 3.10+。可选配置 Jev API key 用于检索更相关的搭建示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文本/图像提示生成含搭建说明、零件清单与 LDraw 文件的完整方案
- 3D 预览与搭建校验，可基于结果继续迭代
- 本地运行免账号，模型可在 GPT 与 Claude 之间选择
- 官方 LDraw 零件库由 npm install 自动下载，路径可用 LDRAW_DIR 自定义

## 适用场景

- 输入一段描述生成可实际搭建的 LEGO 模型与零件清单
- 给一张图片让 Agent 设计对应的 LEGO 搭建方案
- 在本地离线管理自己的模型文件与 API key

## 场景标签

`多模态` · 领域:感知与多模态

## 证据(README 行号)

> L5: **Pip** is an AI agent that takes text and image prompts and generates a buildable LEGO® set. The agent uses an LLM 
> L29: `npm install` downloads the official LDraw parts library to `~/ldraw` if needed. To use a different library folder,

## 星数曲线

```mermaid
xychart-beta
    title "for-real-labs/brickbuilder-ai 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-12-02", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-21", "2026-12-24"]
    y-axis "stars" 35 --> 48
    line [36, 40, 41, 42, 44, 45, 44, 45, 47]
```

2026-11-25 36 → 2026-12-24 47（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ea77ef9a9dd8` · [字段定义](../../DATASET.md)*
