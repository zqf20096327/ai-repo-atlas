# EnragedAntelope/EA_LMStudio

⭐ 29 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/EnragedAntelope/EA_LMStudio) · 个人维护

**ComfyUI 节点：经 LM Studio 接入本地 LLM/VLM**

一个 ComfyUI 自定义节点，通过 LM Studio 本地服务器调用本地 LLM 与视觉模型，提供提示词增强、图像描述生成、推理内容提取、JSON Schema 约束输出、可取消流式生成与 VRAM 自动卸载管理。支持最多 4 张图像输入、自动模型发现、采样器参数控制与推测解码统计。需在 ComfyUI 之外先运行启用本地服务器的 LM Studio（验证版本 0.4.19），Python 3.11+，经 ComfyUI Manager 或 git clone 手动安装。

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

- 通过 JSON Schema 约束解码，输出可直接被下游节点解析
- 利用 LM Studio 推理分割或标签回退提取思考内容（DeepSeek R1/Qwen3/QwQ 等）
- 生成后自动卸载模型释放 VRAM，并与 LM Studio 确认
- 参数回执校验与 tokens/sec、TTFT 等推理统计诊断

## 适用场景

- 在 ComfyUI 工作流中用本地 LLM 把简短想法扩写成文生图提示词
- 用视觉模型给图像生成 schema 约束的 JSON 描述供下游节点使用
- 离线环境下在图像工作流中调用本地大模型

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3:  The most fully-featured LM Studio integration for ComfyUI — auto model discovery, multi-image vision, reasoning ext
> L26: ## Installation
> L39: - **LM Studio** with the local server enabled. Validated against **LM Studio 0.4.19**.

## 星数曲线

```mermaid
xychart-beta
    title "EnragedAntelope/EA_LMStudio 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-06", "2026-12-19", "2026-12-30", "2026-12-31"]
    y-axis "stars" 25 --> 30
    line [26, 27, 28, 29, 29]
```

2026-12-02 26 → 2026-12-31 29（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `00222607e496` · [字段定义](../../DATASET.md)*
