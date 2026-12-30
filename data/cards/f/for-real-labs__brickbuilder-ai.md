# for-real-labs/brickbuilder-ai

⭐ 49 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/for-real-labs/brickbuilder-ai) · [官网](https://brickbuilder.ai) · 组织维护

**面向乐高爱好者的文/图生成可搭建乐高模型的 AI Agent 应用**

BrickBuilder AI 是一个 Web 应用，其 Agent「Pip」接收文本与图像提示词，用 LLM 设计可搭建的乐高模型，进行搭建校验，并生成 3D 预览、搭建说明、零件清单和可下载的 LDraw 文件；用户可对结果追加修改继续搭建。提供云端托管版（购买 credit 使用），也可本地免费运行，需自备 OpenAI/Anthropic/Jev API key；npm install 会下载官方 LDraw 零件库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文本/图像提示词生成可搭建乐高模型（3D 预览、说明书、零件清单、LDraw 文件）
- 搭建校验与基于结果的迭代修改
- 本地运行支持 GPT 与 Claude 模型选择，无需注册账号
- 可选 Jev API key 检索更相关的搭建示例，缺省用关键词搜索

## 适用场景

- 描述想要的模型并一键生成乐高搭建方案
- 上传图片让 AI 设计对应乐高模型
- 本地自备 API key 免费离线搭建生成环境

## 场景标签

 · 领域:创意/生成应用

## 证据(README 行号)

> L5: **Pip** is an AI agent that takes text and image prompts and generates a buildable LEGO® set. The agent uses an LLM 
> L29: `npm install` downloads the official LDraw parts library to `~/ldraw` if needed. To use a different library folder,

## 星数曲线

```mermaid
xychart-beta
    title "for-real-labs/brickbuilder-ai 星数(近 12 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-21", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 35 --> 50
    line [36, 40, 41, 42, 44, 45, 44, 45, 47, 48, 49, 49]
```

2026-12-01 36 → 2026-12-30 49（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `6741b7cd2997` · [字段定义](../../DATASET.md)*
