# rookiestar28/ComfyUI_Text_Processor

⭐ 20 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/rookiestar28/ComfyUI_Text_Processor) · 个人维护

**ComfyUI 的文本处理节点包：文本解析、动态提示与图像自动化工具集**

面向 ComfyUI 用户的自定义节点包，提供 22 个节点，覆盖文本过滤与解析（含 LLM 输出 JSON/代码块提取）、通配符动态提示、全局随机种子编排、图像缩放/拼接/裁剪、文字渲染到图片、Base64 解码及批量保存导出等。双输出设计支持节点链式串联实现多步解析；表达式节点使用受限内置解释器，不执行动态 Python。安装需 ComfyUI Core 0.22.3+ 与 Python 3.10+，可通过 ComfyUI Manager 或 git clone 安装。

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

- 22 个节点覆盖文本处理、动态提示、种子编排与图像/遮罩工作流
- 17 种操作模式的 Advanced Text Filter，支持双输出链式节点串联
- LLM 输出解析：有界 JSON 提取与代码围栏信息串解析
- Global Random Seed 零连线种子控制器，支持分布模式与精度安全回读

## 适用场景

- 为 ComfyUI 工作流解析和清洗 LLM 返回的 JSON/代码块
- 用通配符与表达式构建动态提示词
- 批量替换关键词、从大段文本中提取指定片段
- 在 ComfyUI 中渲染文字到图片并批量保存导出

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: An advanced automation toolkit with 22 production nodes for text processing, reusable storage, dynamic prompts, seed
> L190: * **Release requirements:** ComfyUI Text Processor 1.9.1 requires Python 3.10+ and ComfyUI Core 0.22.3+.

## 星数曲线

```mermaid
xychart-beta
    title "rookiestar28/ComfyUI_Text_Processor 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-12-24"]
    y-axis "stars" 17 --> 21
    line [18, 19, 20, 20]
```

2026-11-25 18 → 2026-12-24 20（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `1162c9469484` · [字段定义](../../DATASET.md)*
