# woletee/torchinfo-viz

⭐ 3 · Python · MIT · 推送 2026-10-31 · [GitHub](https://github.com/woletee/torchinfo-viz) · [官网](https://torchinfo-viz.vercel.app) · 个人维护

**为 PyTorch 模型生成可视化结构报告的 torchinfo 扩展**

基于 torchinfo 的 PyTorch 模型摘要工具，在统计摘要之外生成交互式模型报告，提供 treemap、表格、计算图与数据流视图。使用方式为调用 summary() 传入模型与输入尺寸，生成 HTML 报告在浏览器打开；支持传入真实张量与 dtype 指定。pip 安装，要求 Python 3.10+，MIT 许可，构建于 Tyler Yep 的 torchinfo 之上，安装前需卸载原 torchinfo。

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

- 生成 treemap/表格/图/流四种交互式视图的模型报告
- 支持 input_size、input_data、dtypes 等 summary 配置项
- examples/model_zoo.py 批量生成已知模型报告并在浏览器查看
- 复用 torchinfo 导入接口，pip 一行安装

## 适用场景

- 可视化检查模型层结构与参数分布
- 为 torchvision/MONAI 等已知模型生成结构报告
- 开发调试时查看模型的计算图与数据流

## 场景标签

 · 领域:深度学习开发工具/可视化

## 证据(README 行号)

> L5:  See inside any PyTorch model.
> L68: Built on torchinfo by Tyler Yep (MIT).
> L69: It installs the same `torchinfo` import, so uninstall the original `torchinfo` first.

## 星数曲线

```mermaid
xychart-beta
    title "woletee/torchinfo-viz 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `8a17c766044a` · [字段定义](../../DATASET.md)*
