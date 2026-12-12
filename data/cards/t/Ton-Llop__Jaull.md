# Ton-Llop/Jaull

⭐ 36 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/Ton-Llop/Jaull) · [官网](jaull.tech) · 个人维护 · 中文 README

**为本地用户找出电脑能跑的 LLM 并实测验证**

Jaull 是本地 LLM 选型与运行工具：扫描 CPU、RAM、GPU，询问用途与优先级（质量/速度/平衡/内存），从 Hugging Face 元数据推荐最多五个能装进内存的模型并给出具体文件与理由；支持下载、聊天、本地基准测速，以及启动 llama.cpp 服务器供团队使用（OpenAI API 兼容）。提供 Windows 桌面应用与 Linux/WSL2/Windows 终端界面。内存估算逐项标注来源（读取/推导/假设），排序由带测试覆盖的显式规则生成而非语言模型。CLI run 路径仅支持单文件 GGUF，HIP/ROCm 与 Apple Silicon 未经测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 扫描硬件后按用途推荐匹配的模型与具体文件
- 推荐排序基于显式规则，每项估算标注来源
- 本地基准测速结果可在限定条件下修正排序
- 本地服务器兼容 OpenAI API，带 API key 与 HTTPS 选项

## 适用场景

- 下载前判断哪个模型在自己电脑上跑得动
- 为团队搭建带鉴权的本地模型服务
- 在旧显卡或仅 CPU 的机器上实测模型速度

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L20: fit or that crawls. Jaull does that homework for you: it checks your CPU, RAM and GPU, asks what
> L63: To run models you also need llama.cpp; Jaull installs the official build and checks its SHA-256:
> L103: - **No AI writes the ranking.** The order and the reasons come from explicit rules covered by

## 星数曲线

```mermaid
xychart-beta
    title "Ton-Llop/Jaull 星数(近 11 点)"
    x-axis ["2026-11-14", "2026-11-16", "2026-11-20", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-12"]
    y-axis "stars" 11 --> 38
    line [13, 15, 16, 17, 19, 20, 29, 33, 34, 36, 36]
```

2026-11-14 13 → 2026-12-12 36（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `53b43c5159e8` · [字段定义](../../DATASET.md)*
