# christian-byrne/python-interpreter-node

⭐ 76 · Python · 推送 2026-12-28 · [GitHub](https://github.com/christian-byrne/python-interpreter-node) · 个人维护

**给 ComfyUI 工作流嵌入 Python 脚本的节点**

一个 ComfyUI 自定义节点：工作流入队时执行用户编写的 Python 代码，节点内显示 stdout/err，输入值按 UI 名称在代码中直接访问，修改输入变量即反映为输出值。支持图像、Latent、Mask 等类型，README 说明了变量重赋值与传参的注意事项，并附配色提取、文字贴图等示例。要求 Python 3.10+，通过 git clone 到 custom_nodes 或 ComfyUI Manager（channel 设为 dev）安装。README 明确警示该节点可执行任意用户代码，不应部署在公网可访问的服务器上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 工作流入队时执行 Python 代码，stdout/err 显示在节点内
- 输入值按 UI 名称直接访问，改动反映为输出值
- 通过 git clone 或 ComfyUI Manager（dev 渠道）安装
- 附配色提取、文件夹最新图像、文字贴图等示例片段

## 适用场景

- 在工作流中写 Python 片段处理图像或 Latent 数据
- 从图像自动提取配色并生成 prompt 文本
- 在图像上批量贴加文字

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L21: - Write Python code that executes when the workflow is queued
> L32: 1. `cd` into `ComfyUI/custom_nodes` directory

## 星数曲线

```mermaid
xychart-beta
    title "christian-byrne/python-interpreter-node 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 75 --> 77
    line [76, 76]
```

2026-12-31 76 → 2027-01-01 76（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a09d8c3ae084` · [字段定义](../../DATASET.md)*
