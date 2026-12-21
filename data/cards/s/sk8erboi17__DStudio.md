# sk8erboi17/DStudio

⭐ 35 · TypeScript · BSD-3-Clause · 推送 2026-12-17 · [GitHub](https://github.com/sk8erboi17/DStudio) · 个人维护

**在 Mac 本地运行开源大模型的私有桌面 AI 工作台**

一个面向本地推理的原生桌面应用，将开源权重模型（DeepSeek V4、GLM 5.3、Laguna、Qwen 等）运行在用户自己的 Mac 上，通过单一界面提供聊天、学习路径与 Tutor、编码 Agent、文档协作（Cowork）、设计工作室、图像理解/生成与可选视频生成。内置 ds4、llama.cpp、MLX 三种引擎并自动选择与启动；Agent 动作需真实工具结果与完成回执验证，PDF 引用可定位到原文高亮页。可选 DeepSeek API 或 OpenAI 兼容远程端点补充推理。无下载版构建，需从源码构建；目前仅在一台 96 GB M2 Max 上测试过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 支持 DeepSeek V4、GLM 5.3 Flash、Laguna S 2.1、Qwen 本地运行，自动选择 ds4/llama.cpp/MLX 引擎
- Agent 动作以工具结果与完成回执验证；PDF 引用打开原文页并高亮引文
- 编码 Agent 可切换 pi 或 OpenCode 作为执行循环，带 Open IDE 视图与 Task Graph 检查
- 可选 DeepSeek API 或 OpenAI 兼容端点提供推理，其余工具保持本地运行

## 适用场景

- 在离线环境下对本地代码和文档进行 AI 对话与编码协作
- 不将文件上传云端的前提下处理 PDF、表格与演示文稿
- 从目标、PDF 和链接生成交互式学习路径并逐块请教 Tutor
- 使用离线设计系统生成并导出界面

## 场景标签

`编码 Agent` `推理引擎` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L5: **Run open-weight models such as DeepSeek V4, GLM 5.3, Laguna and Qwen on your own Mac and put them to work on your 
> L19: DStudio is one desktop application for local AI. It runs large open-weight
> L26: **Who it is for.** People with a high-memory Apple Silicon Mac who want capable

## 星数曲线

```mermaid
xychart-beta
    title "sk8erboi17/DStudio 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-18", "2026-12-21"]
    y-axis "stars" 34 --> 37
    line [36, 35, 35]
```

2026-11-22 36 → 2026-12-21 35（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `55a3160c59c5` · [字段定义](../../DATASET.md)*
