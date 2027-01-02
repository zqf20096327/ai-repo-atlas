# RitOnchain/awesome-free-private-ai

⭐ 86 · Python · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/RitOnchain/awesome-free-private-ai) · [官网](https://x.com/RitOnchain) · 个人维护

**在笔记本本地离线运行 6GB 压缩版大模型的图文安装指南**

一个分步安装指南仓库，自带安装与启动脚本：从 Hugging Face 下载 Loyal AI 发布的 6.16 GB 压缩版 Qwen 3.8 27B 模型（Apache 2.0），在本地构建 llama.cpp 引擎并运行，通过浏览器聊天，可经 OpenAI 兼容 API 接入其他应用，也可在手机浏览器访问。指南明确声明为非官方教程，不包含模型文件，Windows/Mac 步骤未经实测验证，模型分数来自其制作方。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令完成模型下载、补丁与引擎构建，支持断点续传
- 启动脚本支持 --phone 模式，局域网内手机浏览器访问
- 提供 OpenAI 兼容 API 端点与 curl/Python 示例
- 可选启用 CUDA 加速，无显卡时回退 CPU 运行

## 适用场景

- 在个人电脑上离线运行一个私人聊天助手
- 在家用 Wi-Fi 里从手机访问电脑上运行的模型
- 把本地模型接入支持自定义 OpenAI 兼容服务器的应用

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L313: All credit for the model goes to the people who made it. This repo is only a setup guide and contains no model fil
> L94: git clone https://github.com/RitOnchain/awesome-free-private-ai
> L216: While it runs, your computer also offers the same kind of API that most AI apps already speak. Any app that lets y

## 星数曲线

```mermaid
xychart-beta
    title "RitOnchain/awesome-free-private-ai 星数(近 12 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 15 --> 92
    line [21, 69, 71, 77, 78, 79, 80, 81, 84, 85, 86, 86]
```

2026-12-18 21 → 2027-01-02 86（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a7a31812cb5a` · [字段定义](../../DATASET.md)*
