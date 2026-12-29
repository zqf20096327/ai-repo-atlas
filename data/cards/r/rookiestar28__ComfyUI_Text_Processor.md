# rookiestar28/ComfyUI_Text_Processor

⭐ 20 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/rookiestar28/ComfyUI_Text_Processor) · 个人维护

**ComfyUI 文本/图像处理节点包：23 个工作流自动化节点**

为 ComfyUI 提供的 23 个自定义节点套件，覆盖文本处理（分割、过滤、正则）、可复用文本存储、动态 wildcard 提示词、种子编排、图像与蒙版处理（裁剪、拼接、Base64 解码、缩放）、分辨率选择与导出等。内置受约束的表达式解释器，不执行动态 Python；LLM 解析节点包含有界 JSON 提取与 Markdown 清理。支持 Python 3.10+、ComfyUI Core 0.22.3+，经 ComfyUI Manager 或 git clone 安装；美学评分依赖需另行 pip 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 23 个节点覆盖文本、wildcard、种子、图像/蒙版、组合与导出
- LLM 解析节点包含有界 JSON 提取与输入安全诊断
- 内置 allowlist 表达式解释器，无动态 Python 执行
- 空输入默认跳过并告警，工作流可继续运行

## 适用场景

- 在 ComfyUI 工作流中做文本清洗与动态提示词展开
- 用全局随机种子节点统一管理多个工作流的种子
- 批量加载、裁剪、拼接图像并安全导出到 output 目录

## 场景标签

`提示工程` `图像生成` `图像视频处理` · 领域:Agent 开发

## 证据(README 行号)

> L3: An advanced automation toolkit with 23 production nodes for text processing, reusable storage, dynamic prompts, seed
> L220: * **Release requirements:** ComfyUI Text Processor 1.10.0 requires Python 3.10+ and ComfyUI Core 0.22.3+.

## 星数曲线

```mermaid
xychart-beta
    title "rookiestar28/ComfyUI_Text_Processor 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-30 20 → 2026-12-29 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 low · 依据 README sha `bd69f785e5c0` · [字段定义](../../DATASET.md)*
