# sk8erboi17/DStudio

⭐ 35 · TypeScript · BSD-3-Clause · 推送 2026-12-17 · [GitHub](https://github.com/sk8erboi17/DStudio) · 个人维护

**在 Mac 本地运行开源权重模型的桌面 AI 工作台**

一个原生桌面应用，把 DeepSeek V4、GLM 5.3、Qwen、Laguna 等开源权重模型跑在本机，提供聊天、学习路径/Tutor、编程 Agent（Plan/GSA/RSA 工作流）、文档协作 Cowork、设计工作室与本地图像理解/生成/编辑，可选 MiniMax H3 视频。模型执行与项目文件留在本机，无遥测、默认仅监听 localhost；Agent 动作需真实工具结果与完成回执才算完成，PDF 引用会打开原文高亮页。目前无可下载构建，只能从源码编译；仅在 96 GB M2 Max 上测试过。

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

- 通过 ds4、llama.cpp 或 MLX 在本地运行多个开源权重模型，自动选择引擎
- 编程 Agent 读取、编辑并核验所选文件夹内的文件，可换用 pi 或 OpenCode 作为 agent 循环
- PDF 引用打开原始页面并高亮引文，Agent 动作以工具结果与完成回执为准
- 内置 25 套离线设计系统的 Design 工作室与 Learn 学习路径/Tutor

## 适用场景

- 在高内存 Apple Silicon Mac 上本地处理代码与文档而不上传
- 用本地模型做带来源核验的深度研究与 PDF 阅读
- 本地生成与迭代完整界面设计并导出
- 在本机文件上运行有任务图检查的编程 Agent

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L5: **Run open-weight models such as DeepSeek V4, GLM 5.3, Laguna and Qwen on your own Mac and put them to work on your 
> L19: DStudio is one desktop application for local AI. It runs large open-weight
> L26: **Who it is for.** People with a high-memory Apple Silicon Mac who want capable

## 星数曲线

```mermaid
xychart-beta
    title "sk8erboi17/DStudio 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-12-18", "2026-12-19"]
    y-axis "stars" 34 --> 37
    line [36, 35, 35]
```

2026-11-20 36 → 2026-12-19 35（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `2538bd88d67b` · [字段定义](../../DATASET.md)*
