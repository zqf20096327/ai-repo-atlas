# for-real-labs/brickbuilder-ai

⭐ 44 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/for-real-labs/brickbuilder-ai) · [官网](https://brickbuilder.ai) · 组织维护

**给玩家和创作者：文本/图片提示生成可搭建的 LEGO 模型**

Pip 是一个 AI agent，接收文本与图像提示，调用 LLM 设计模型并检查可搭建性，输出 3D 预览、搭建说明、零件清单与可下载的 LDraw 文件，支持基于结果继续迭代修改。提供云端托管版（购买 credits 使用），也可用自己的 API key 免费本地运行；本地运行需 Node.js 18+ 与 Python 3.10+，npm install 会下载 LDraw 官方零件库。GPT 模型用 OpenAI key，Claude 模型用 Anthropic key，可选接入 Jev 检索相关搭建示例。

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

- 文本与图像提示生成可搭建 LEGO 模型，附带搭建说明与零件清单
- 输出可下载的 LDraw 文件与 3D 预览
- 支持多模型选择：GPT 走 OpenAI key，Claude 走 Anthropic key
- 本地运行无需账号，模型保存在本机

## 适用场景

- 输入一段描述生成一套可实际搭建的 LEGO 模型
- 上传图片让 agent 设计对应模型并导出零件清单
- 在已有生成结果上继续提修改意见迭代搭建方案

## 场景标签

`多模态` · 领域:感知与多模态

## 证据(README 行号)

> L5: **Pip** is an AI agent that takes text and image prompts and generates a buildable LEGO® set. The agent uses an LLM 
> L29: `npm install` downloads the official LDraw parts library to `~/ldraw` if needed. To use a different library folder,

## 星数曲线

```mermaid
xychart-beta
    title "for-real-labs/brickbuilder-ai 星数(近 9 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-12-02", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-18"]
    y-axis "stars" 33 --> 46
    line [34, 36, 40, 41, 42, 44, 45, 44, 44]
```

2026-11-19 34 → 2026-12-18 44（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `e789a42feca6` · [字段定义](../../DATASET.md)*
